# avatar-bins

Avatar OS 的二进制资产仓库。**代码仓库不再跟踪这些文件**，构建/测试前用
`tools/fetch_bins.sh` 从本仓库的 Release 拉取并校验 sha256。

## 发布

- Release tag: `bins-20261203`
- 对应代码仓库 commit: `3009642`（dev 上 merge `407d44b` 之前的内容即为其父链）
- 大文件（rootfs-x86_64、aarch64 linux.bin）以 `.gz` 压缩存放；
  `tools/fetch_bins.sh` 会解压后按清单 sha256 校验。
- 资产列表与校验和见 [`bins.manifest`](bins.manifest)：
  ```
  <sha256> <size> <代码仓库中的目标路径> <本仓库 Release 资产名>
  ```

## 包含什么

| 类别 | 说明 |
|---|---|
| `imgs/rootfs-*.img` | 预编译动态 rootfs（apps / racetest / rt-trace suite 用） |
| `imgs/guests/**` | guest Linux 内核/initrd/DTB（VMM 测试 + make rootfs 用） |
| `apps/busybox-*` | 静态/动态 busybox（rootfs 构建用） |
| `apps/nginx-aarch64`、`apps/dropbear-2024.86/dropbearmulti-aarch64` | 第三方预编译 |
| `apps/busybox-1.37.0.tar.bz2` | busybox 源码包 |

**不包含**：`apps/vmm-run-*`（由 `make` 从 `apps/c/vmm_run.c` 生成）、
`imgs/guests/aarch64/kvmm-run`（已废弃）、文档图片。

## 在代码仓库里拉取

```bash
tools/fetch_bins.sh            # 默认从本仓库 bins-20261203 下载
BINS_TAG=... tools/fetch_bins.sh
```

脚本会跳过已存在且 sha256 匹配的文件，只下载缺失/损坏的。
