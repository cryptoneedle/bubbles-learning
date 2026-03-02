# 规范
`type: [scope] 描述 #需求ID` 示例：`feat: [git] Git使用规范`

| type     | 说明                        |
| -------- | ------------------------- |
| feat     | 新功能                       |
| fix      | bug修复                     |
| refactor | 重构                        |
| perf     | 提高性能的改动                   |
| docs     | 文档                        |
| test     | 测试                        |
| style    | 格式                        |
| build    | 构造工具的或者外部依赖的改动            |
| chore    | 构建过程或辅助工具的变动              |
| revert   | 执行 git revert 打印的 message |

scope: 用于说明 commit 影响的范围，比如：数据层、业务层、控制层、视图层，或者是用户，功能模块等