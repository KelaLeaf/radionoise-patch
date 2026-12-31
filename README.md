# RADIONOISE 内核补丁

RADIONOISE 的可选内核补丁，基线为 Pumpkin `0.3.1+26.4.1-26.70`（master 提交 `b2e8a2134fb63752a0934a12db7e35839d38e3b6`）。

## 改动

- 区域 tick 收窄：`World` 增加 `tick_owned`，按区域过滤 active chunks。环境变量 `RADIONOISE_TICK_OWNED=min_x,min_z,max_x,max_z` 设定保留的区块范围；不设时保持原行为。
- 区块 Zobrist 状态摘要：新增 `pumpkin-world::state_hash`，区块摘要缓存在 `ChunkData` 上，运行时方块写入按增量更新；`World::chunk_state_digest` 与 `World::region_state_digest` 供宿主读取。
- 插件区块写入路径（`ChunkHandle::set_block_state`）同步更新摘要。

补丁只修改 Pumpkin，插件本体不依赖它。

## 应用

```sh
git clone https://github.com/Pumpkin-MC/Pumpkin
cd Pumpkin
git checkout b2e8a2134fb63752a0934a12db7e35839d38e3b6
git apply /path/to/radionoise-patch/patches/0001-region-tick-and-state-hash.patch
cargo build --release
```

`patches/0001-region-tick-and-state-hash.patch` 覆盖 9 个文件，已用 `git apply --check` 在基线提交上验证。

## 许可

补丁修改 GPL-3.0 的 Pumpkin，本仓按 GPL-3.0 发布，见 `LICENSE`。

## 仓库

- GitHub：<https://github.com/KelaLeaf/radionoise-patch>
- CNB 镜像：<https://cnb.cool/cerasusdream/radionoise-patch>
- 主仓：<https://github.com/KelaLeaf/radionoise>
