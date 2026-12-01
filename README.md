# TRPG Chat 工具

- [骰式解析](dice/README.md)提供掷骰、整数运算和保留高低骰。使用 JDK 17 或更新版本，可独立编译。
- [人物卡文件](character-card/README.md)描述团录 JSON 交换格式 v1，并提供独立 TypeScript 编码与校验。获得输入文件后，先检查字节数，然后将 UTF-8 文本传给校验器。

```sh
javac -encoding UTF-8 -d out dice/chat/tabletop/dice/DiceExpression.java
npx --yes --package typescript@5 tsc --strict --target ES2022 --module commonjs --outDir out character-card/src/cocCharacterFile.ts
```

本仓采用 [Apache License 2.0](LICENSE)。
