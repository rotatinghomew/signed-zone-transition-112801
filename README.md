# 赛事域 DNSSEC 换钥值守

权威区、上级委派、递归探针和密钥管理的值班记录采用各自的时间和版本标识。

资料由本地演练端按送达顺序输出，来源角色和字段含义见 `fixtures/contract.json`。这些是合成记录。业务时间来自记录中的时刻或区间。游标仅说明记录何时交到值班方，同一来源迟送的见证仍需保留其原有时间和范围。

## 读取值班记录

Python 3.11.2 已包含所用标准库。进入项目目录即可查看前五条记录和运行回放测试。

```bash
python3 replay.py --limit 5
python3 -m unittest discover -s tests -v
````

响应是 UTF-8 JSON 对象。顶层 `after` 是下一次读取使用的游标，`remaining` 是未读的记录数。`records` 中每条包含 `cursor`、`kind`、`origin`、`ref` 和 `data`。`ref` 是本份演练资料内的稳定引用。可用 `--after` 继续读，起点为 0，重复读取同一页会返回相同记录，不改变资料。

## 数据约定

演练区为 scoreboard.example.。所有时刻是从演练起点计数的整秒。签名见证填入合成密钥标识，应用无需发送 DNS 请求、保存密钥或自行签名。
