# 🤐 Nexles

[![npm](https://img.shields.io/npm/v/nexles?style=flat-square&label=npm&logo=npm&labelColor=FF2F0A&color=FFE1DB)](https://www.npmjs.com/package/nexles)&nbsp;
[![downloads](https://img.shields.io/npm/dy/nexles?style=flat-square&label=%F0%9F%93%A5%20downloads&labelColor=FF2F0A&color=FFE1DB)](https://www.npmjs.com/package/nexles)&nbsp;
[![license](https://img.shields.io/github/license/kh4f/nexles?style=flat-square&label=%F0%9F%9B%A1%EF%B8%8F%20license&labelColor=FF2F0A&color=FFE1DB)](https://github.com/kh4f/nexles/blob/main/LICENSE)

**Nexles** /ˈnɛksəlz/ is a **Next.js patch** that prevents it from **modifying your `tsconfig.json`**.

## 🕹️ Usage

Run `nexles` to patch your local Next.js installation (`node_modules/next`):

```bash
bunx nexles
```

To apply the patch automatically after every dependency install, add it to your `prepare` script:

```json
"scripts": {
  "prepare": "bunx nexles"
}
```