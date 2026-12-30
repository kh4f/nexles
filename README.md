# 🛡️ tskeep

[![npm](https://img.shields.io/npm/v/tskeep?style=flat-square&label=npm&logo=npm&labelColor=0062EB&color=DBE4FF)](https://www.npmjs.com/package/tskeep)&nbsp;
[![downloads](https://img.shields.io/npm/dy/tskeep?style=flat-square&label=%F0%9F%93%A5%20downloads&labelColor=0062EB&color=DBE4FF)](https://www.npmjs.com/package/tskeep)&nbsp;
[![license](https://img.shields.io/github/license/kh4f/tskeep?style=flat-square&label=%F0%9F%9B%A1%EF%B8%8F%20license&labelColor=0062EB&color=DBE4FF)](https://github.com/kh4f/tskeep/blob/main/LICENSE)

A Next.js patch that prevents it from modifying your `tsconfig.json`

## 🕹️ Usage

Run `tskeep` to patch your local Next.js installation (`node_modules/next`):

```bash
bunx tskeep
```

To apply the patch automatically after every dependency install, add it to your `prepare` script:

```json
"scripts": {
  "prepare": "bunx tskeep"
}
```