# 并发写入故障：脱敏演练案例


> 本文件为并发修复正本示例；`example-concurrency.md` 为简版。台账内部态 done/pending/unknown 映射到单项状态词表（通过/未通过/未验证/不适用）：done=通过（附证据）、pending/unknown=未验证。
> **性质：**以下仓库、代码、运行记录和推送过程均为虚构示例，不代表真实仓库或已执行操作。文中“120 并发”等数字是任务设定的验收目标，不是实测结果；限长阈值是经验默认值，需由仓库所有者按业务调整。

## 案例背景

目标仓库占位地址：`<owner>/agent-repo-doctor`。假设服务提供追加记录接口。压测演练设定为同时提交 120 个独立请求，预期每个请求都产生一条可读取记录；演练观察到只剩 1 条可读。这个“观察”属于虚构场景设定，未在真实环境验证。

处理边界：默认不向外部通道发送材料；逐次单独确认后，仅可发送已独立核实为无需身份验证即可由公众取得、无敏感内容且为任务所必需的最小材料。私有或公开性不明的代码即使脱敏、截短或获授权也绝不外发；任何外部模型通道不得接收密钥、凭据、私人代码或可识别个人/组织的信息。会话可能被服务方保存。通道额度或模型撞限时，暂停外发并按已核实的通道规则轮换；没有确认可用的通道就转为本地处理，不猜额度、不绕过限制。

## 查证门与诊断

1. **确认正本与范围：**以所有者指定的当前分支及工作区文件为审查正本；记录分支、提交标识和日期后再改动。此案例不含真实标识，实际正本和日期未证实。
2. **复现与证据：**在隔离测试环境运行并发脚本，保存请求数、成功数、可读记录数、记录序号和错误分类。示例中的“120 请求、1 条可读”是场景设定；实际复现结果未实测。
3. **定位根因：**审查假设中的实现后发现读—改—写由多个 `await` 分隔：读取当前集合后，异步等待校验/持久化，再基于旧快照写回。并发任务可能都读到相同旧状态，随后互相覆盖；“单记录”是此演练给定现象，真实根因仍须以调用轨迹或测试证据确认。
4. **制定修复：**在单一写入边界串行化完整的读—校验—分配序号—写入事务；避免只锁住其中一个 `await`。对输入采用流式读取并在累计字节达到上限时立即拒绝，避免先将无界请求体完整载入内存。上限值需基于业务和资源测量确定；未测量前使用的任何数值仅为经验默认值。
5. **复核前基线：**先记录原始失败用例及可观察证据，再提交修复。若不能复现，就保留“根因未证实”，不把假设写成已确认事实。

## 修复方案（伪代码）

以下仅为虚构伪代码，语法、锁语义、持久化原子性和流式接口均未在真实框架验证。

```text
constant MAX_BODY_BYTES = configured_limit  # 经验默认值须由本地测量与业务确认

function read_bounded_stream(stream):
    # 按剩余配额增量读：单次读取不超过剩余额度，增量解析，
    # 任一时刻缓冲有界；超限立即拒绝且零提交。限解码展开与嵌套深度。
    parser = incremental_parser(max_depth=configured_depth_limit)
    total = 0
    while total <= MAX_BODY_BYTES:
        chunk = await stream.read_at_most(MAX_BODY_BYTES + 1 - total)
        if chunk is EOF: break
        total += byte_length(chunk)
        if total > MAX_BODY_BYTES:
            raise PayloadTooLarge   # 不交付已读部分，不提交
        parser.feed(chunk)          # 增量解析，不全量缓冲后 parse
    return parser.finish()

async function append(request):
    payload = await read_bounded_stream(request.body)
    key = require_idempotency_key(request)

    return await serialized_transaction(async state:
        if state.idempotency.contains(key):
            return state.idempotency.result_for(key)

        next_sequence = state.last_sequence + 1
        record = make_record(next_sequence, payload)
        # 幂等键与结果须同事务落库：存储层对 key 建唯一约束，
        # 键、序号、记录与结果原子提交；跨进程亦然，进程内锁不够。
        await state.storage.write_atomically(record, key, unique_constraint=key)
        return record
    )
```

重试须用新流/新请求体，不得重用已消费的请求流；同键异体按冲突处理。串行化必须覆盖序号分配与持久化提交的完整临界区。若服务运行于多个进程或多个节点，进程内互斥锁不够；应使用存储层事务、唯一约束或具备一致性保证的队列，并以故障注入和并发测试验证。此部署条件在示例中未证实。

## 虚构压测脚本骨架

脚本是方法草案，不是可直接运行的实现。并发度、请求量和限长值均应从测试配置注入；下列 120 是本案例指定的验收目标，并非实测性能结论。

```text
test "concurrent append preserves records":
    run_id = fresh_isolated_run()
    requests = make_distinct_requests(count=120, run_id=run_id)
    results = await concurrently_send(requests, concurrency=120)

    readable = await storage.list_records(run_id)
    assert count(successful(results)) == 120
    assert count(readable) == 120
    assert all_unique(map(record.sequence, readable))
    assert all_expected_request_ids_present(readable, requests)

test "retry is idempotent":
    request = request_with_key("synthetic-key")
    first = await send(request)
    retry = await send(request)
    assert retry == first
    assert count_records_for_key("synthetic-key") == 1

test "throttling is bounded":
    responses = await burst_above_configured_rate_limit()
    assert accepted_and_throttled_counts_match_policy(responses)
    assert throttled_responses_are_retryable_or_final_by_contract(responses)

test "oversized stream is rejected without full buffering":
    response = await send_stream(body_larger_than_configured_limit())
    assert response.status == configured_payload_too_large_status
    assert no_record_was_committed_for(response.request_id)
    assert observed_buffering_never_exceeds_configured_bound()
```

运行时应使用全新隔离数据集，并在结束后清理合成记录。不要把测试密钥、真实用户数据或生产请求体放入日志、工单或外部模型会话。实际压测环境、速率策略与资源上限均未证实。

## 判据表

| 检查项 | 通过判据 | 本案例状态 |
|---|---|---|
| 并发可读性 | 120 个合成请求均成功，且 120 条对应记录均可读 | 验收目标；未实测 |
| 序号唯一 | 所有已提交记录的序号无重复，且顺序符合存储契约 | 验收目标；未实测 |
| 幂等重试 | 同一幂等键重放不新增记录，返回契约约定的同一结果 | 验收目标；未实测 |
| 节流 | 超过配置速率时按接口契约明确接受或拒绝；无静默丢失 | 验收目标；阈值未证实 |
| 超大请求拒绝 | 超过配置字节上限即拒绝，不提交记录，且流式处理不无界缓冲 | 验收目标；上限未证实 |
| 原子性与多实例 | 失败/重试及多写入者情况下无重复序号、半提交或覆盖 | 验收目标；部署拓扑未证实 |
| 第二路独立复核 | 不看实现细节的第二检查者独立审阅根因证据、竞态窗口、事务边界、测试覆盖和敏感信息边界；异议解决并留记录 | 流程要求；本虚构案例未执行 |
| 本地验绿 | 在指定正本上运行相关测试及约定的完整检查，记录命令、环境、退出状态和提交标识 | 流程要求；未实测、未验证绿 |
| 推送 | 仅在复核通过、本地检查通过、无未授权文件且所有者授权后推送；保存远端回执与目标提交标识 | 目标闭环步骤；未推送 |

## 第二路复核与推送闭环

第二路复核应由独立人员或独立检查流程完成，不复用实现者的结论；只向外部通道提供经逐次确认、已独立核实为公开且无敏感内容的最小材料（差异摘要、测试判据和必要伪代码亦须满足此条件；私有代码的摘要不外发）。若额度或服务限制不清楚，先查证；不可用则改为本地复核。外部意见只作为审查线索，计数、通过状态和最终结论必须由本地同口径复测确认。

完成真实任务时，按“复现并留证 → 修复 → 针对性测试 → 全量约定检查 → 第二路独立复核 → 检查差异与敏感信息 → 经授权推送 → 核对推送回执”闭环。任一环节未执行，就明确标为未验证/未完成，不得宣称修复已验绿或已推送。本文件中的闭环仅为流程说明，没有真实运行或推送证据。
