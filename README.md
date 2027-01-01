# RADIONOISE 内核补丁

RADIONOISE 的可选内核补丁，基线为 Pumpkin `0.3.1+26.4.1-26.70`（master 提交 `b2e8a2134fb63752a0934a12db7e35839d38e3b6`）。

## 改动

- 区域 tick 收窄：`World` 增加 `tick_owned`，按区域过滤 active chunks。环境变量 `RADIONOISE_TICK_OWNED=min_x,min_z,max_x,max_z` 设定保留的区块范围；不设时保持原行为。
- 区块 Zobrist 状态摘要：新增 `pumpkin-world::state_hash`，区块摘要缓存在 `ChunkData` 上，运行时方块写入按增量更新；`World::chunk_state_digest` 与 `World::region_state_digest` 供宿主读取。
- 插件区块写入路径（`ChunkHandle::set_block_state`）同步更新摘要。
- 摘要以世界自定义数据的形式交给插件，读取时实时计算、不写入存档：命名空间 `radionoise` 下，键 `region_state_digest:<x>:<z>:<side>` 返回区域摘要（`side` 为每边区块数，8 即 8×8 区块），键 `chunk_state_digest:<x>:<z>` 返回区块摘要，值都是 32 字节的 NBT 字节数组；键 `region_loaded_mask:<x>:<z>:<side>` 返回已加载区块的位掩码（8 字节小端，第 `x * side + z` 位为 1），插件据此只在区域全部区块都已加载时比较摘要。插件用现有的 `World::get_custom_data` 读取；未打补丁的服务器上这些键返回 `None`。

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
