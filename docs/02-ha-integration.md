# 02 接入 Home Assistant

## 添加 androidtv 集成

HA → 设置 → 设备与服务 → 添加集成 → 搜 `Android TV` → 填盒子 IP。

因为 T1 的 `ro.adb.secure=0`（见 [docs/01](01-device.md)），**不会弹电视上的配对码**，
连上就直接出实体。如果卡住，先手动确认端口：

```bash
adb connect 192.168.1.20:5555     # 只用来确认端口开着，不用它下发命令
```

> 💡 **为什么只走 HA、不动本机 adb**：T1 的 `ro.adb.secure=0` 让现代 adb host 连上后立刻 `offline`（见 [docs/01](01-device.md) 第 11 节），所以本机 `adb` 本就用不了；而 HA 的 androidtv 集成是纯 socket 实现的 adb 协议，能正常下命令。**另外记住 adbd 是单会话的**——任何能成功握手的 adb 客户端（电脑、脚本、别的集成）同一时刻只能有一个连着，多一个就会把 HA 挤掉。所以调试统一用 `adb_helper.py`（走 HA 通道，不占本机会话），别另起 adb 客户端。

集成成功后会有两个实体：

```
media_player.android_tv_192_168_1_20
remote.android_tv_192_168_1_20
```

实体 ID 里的点被替换成下划线，记住这个命名规则，后面所有脚本都用它。

---

## 把名字改成中文

默认实体名是 `Android TV 192.168.1.20`，在活动日志、面板里都很丑。改设备名即可：

```python
# 通过 WebSocket
ws.send({
    "type": "config/device_registry/update",
    "device_id": "<设备注册表里的 id>",
    "name_by_user": "斐讯 T1 盒子",
})
```

设备 id 怎么拿：

```python
ws.send({"type": "config/device_registry/list"}, callback=...)
```

在结果里找 `identifiers` 含 `androidtv` 的那条。

改完之后：

- `media_player.*` 的 friendly_name 立刻变「斐讯 T1 盒子」
- 活动（logbook）里显示的就是中文名，不再是「Android TV 192.168.1.20」

> 实体 ID 本身不会变，脚本里继续用 `media_player.android_tv_192_168_1_20` 就行。
> 但如果用的是 `customize`（在 `configuration.yaml` 里按实体 ID 写 `friendly_name`），
> 盒子换 IP 后实体 ID 会变，这条 customize 也得跟着改（见下文「盒子换了 IP 怎么办」）。

---

## 让 T1 出现在活动页

如果你的活动页（`activity` 视图）用的是 logbook 卡 + `entities` 白名单，
白名单里要手动加上这个 `media_player`，否则它的一切动作都不会显示。

```yaml
type: logbook
entities:
  - media_player.xiaomi_tv
  - media_player.android_tv_192_168_1_20   # 加这一行
```

---

## 离线自愈（强烈建议）

盒子断电重启、或者路由器重启后，androidtv 集成经常**卡在 `unavailable` 不再自动恢复**，
必须手动「重新加载集成」。

加一条自动化，掉线满 10 分钟自动重载一次：

```yaml
- id: t1_box_reload_when_offline
  alias: "[T1盒子] 离线自动重载集成"
  mode: single
  max_exceeded: silent
  trigger:
    - platform: state
      entity_id: media_player.android_tv_192_168_1_20
      to: "unavailable"
      for:
        minutes: 10
  action:
    - service: homeassistant.reload_config_entry
      target:
        entity_id: media_player.android_tv_192_168_1_20
```

为什么是 10 分钟：盒子关机时也会变成 unavailable，如果只等 1 分钟就会不停重载，日志全是噪音。
10 分钟能覆盖「开机 + adb 起来」的时间，又不会因为临时断网误触发。

---

## 盒子换了 IP 怎么办

androidtv 集成的 config entry 把 host 写死，实体 ID 又按 host 生成（`android_tv_<ip>`，点换成下划线）。
盒子 DHCP 换了地址之后，HA 里会是这个样子：

- 旧实体直接消失（`GET /api/states/media_player.android_tv_<旧IP>` 返回 404）；
- 新实体在新 IP 名下重新生成，`friendly_name` 回到 `Android TV <新IP>`，之前 customize 的中文名也失效。

处置三步，一步都别漏：

1. **改集成里的 host**：设置 → 设备与服务 → Android TV → 配置 → 填新 IP，保存后重载集成（或直接重启 HA）。
   如果 UI 改不进去，可以停 HA 后改 `.storage/core.config_entries` 里该 entry 的 `data.host`，改前先备份。
2. **全库把旧实体 ID 换成新的**。引用通常不止一处：T1 遥控视图、总览里的 T1 卡片、遥控器总面板、
   `customize` 的实体名、离线自愈与发文字自动化、活动页的中文翻译字典：
   ```bash
   grep -rn "android_tv_192_168_<旧IP>" /config --exclude="*.db*" --exclude="*.log*"
   ```
   Lovelace 是 storage 模式的话配置在 `config/.storage/lovelace.*`，改完要重启 HA（或等配置重载），
   前端刷新才会重新拉到 `lovelace/config`。
3. **核对面板指向的确实是这个盒子**：用 WebSocket 拉服务端配置看每个控件的 `target.entity_id`，
   再走一次 `androidtv.adb_command`（`dumpsys window | grep mCurrentFocus`）看回显是不是盒子当前前台。

> ⚠️ 多台 Android TV、或同一台电视被重复添加过集成时，实体名长得一模一样（都是 `media_player.android_tv_<ip>`）。
> 面板引用错的话会「按钮有响应，但控制的是另一台电视」——详见 [docs/06](06-pitfalls.md) 第 16 条。
> 脚本里自动挑实体的地方（`adb_helper.py` / `build_remote_view.py`）检测到多台会直接拒绝，要求显式设 `TV_ENTITY`。

> 💡 最省事的预防是路由器上给盒子做 DHCP 静态绑定。

---

## 验证连通

```bash
python scripts/adb_helper.py "getprop ro.build.version.release"
# 7.1.2
```

能返回版本号，说明 HA → adb → 盒子的链路通了，可以开始做遥控面板。
