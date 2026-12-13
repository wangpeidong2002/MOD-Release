# MOD-Release

MOD Rhino 插件的公开更新仓库。这里只分发安装文件、运行依赖和签名清单。

## 下载与安装

当前版本为 **MOD 1.0.411**，发布于 2026 年 12 月 13 日。

- [下载完整安装器](https://raw.githubusercontent.com/wangpeidong2002/MOD-Release/main/Release/MODInstaller-1.0.411.exe)
- [下载完整安装包](https://raw.githubusercontent.com/wangpeidong2002/MOD-Release/main/Release/MOD-package-1.0.411.zip)
- [版本说明](https://github.com/wangpeidong2002/MOD-Release/releases/tag/v1.0.411)
- [对应源码和验证说明（需仓库访问权限）](https://github.com/wangpeidong2002/MOD/blob/2809329a1f236902f3b3534b03a5bde21bcbde5b/docs/RELEASE_1.0.411.md)

修复型材加工图等距孔列在前后壁投影重合时中间孔残留的问题。按实际孔形及标注逐排核对，保留首末孔、孔距和独立定位。改进俯视图短边与相邻斜切面的尺寸核对。

请先保存模型并关闭 Rhino，再运行完整安装器，确保外壳、核心与依赖一起更新。手动安装请完整解压 ZIP，并保留所有相对目录。详见[安装说明](Release/安装说明.txt)。

## 固定更新路径

- 当前完整更新清单为 `Release/bundle-v2-latest.json`
- 兼容完整更新清单为 `Release/bundle-latest.json`
- 旧版核心更新清单为 `Release/latest.json`
- 签名核心为 `Release/MODCreo.dll`

客户端只接受本仓库 `main` 分支下的固定 GitHub Raw 地址。客户端会校验 RSA-PSS 签名和 SHA-256，完整更新还会校验文件大小。

## 发布约束

- `latest.json` 中的 SHA-256 必须与同目录的 `MODCreo.dll` 完全一致。
- 请保留 `Release`、`latest.json` 和 `MODCreo.dll` 的原名及相对位置。
- 完整安装时保留 DLL、JSON、`EmbeddedResource` 和 `runtimes` 的目录结构。
- 版本化 ZIP 和 EXE 发布后不可覆盖。固定清单与对应文件须在同一次提交中更新。
- `latest.json` 保留旧版核心更新兼容。涉及外壳或依赖的升级请使用完整安装器或 ZIP。
