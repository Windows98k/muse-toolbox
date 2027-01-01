# 小米精简常见问题

下面每条都来自真实 issue 里的报错与实测，不是凭空写的。只写核实过的内容。

## Q1：卸载 SystemHelper 时报 `Failure [only root can delete system app for a particular user]` 怎么办？

**现象**：跑 `debloat.bat` 时，`com.mobiletools.systemhelper` 这一行报：

```
Failure [only root can delete system app for a particular user]
```

**原因**：同一个包在不同机型、不同系统版本上的结果不一样。有的机型上它能正常用 `pm uninstall --user 0` 卸掉（有用户在小米 15、澎湃 OS 3 上实测卸载成功）；有的机型/版本上它被锁定为系统应用，不用 root 就卸不掉，就会报上面这个错。包名本身没有变，`com.mobiletools.systemhelper` 在澎湃 OS 3 上仍是这个名字。

**解决**：跳过即可，不影响脚本里其他包的卸载。广告总闸 MSA（`com.miui.msa.global`）能正常卸掉的话，系统广告已经大幅减少。不必为这一个包去 root。

**问题来源**：

- <https://github.com/chokoketsu/SystemHelper-Remover/issues/1>
- <https://github.com/Eynnzerr/TelemetryCleaner/issues/68>（该包仍存在，路径 `/system/priv-app/SystemHelper`）

## Q2：恢复时报 `Unknown command: install-existing` 怎么办？

**现象**：跑 `restore.bat`（或手动执行 `pm install-existing`）时报：

```
Unknown command: install-existing
```

**原因**：这是安卓版本问题，不是 ADB 版本问题，也不是脚本写错。`install-existing` 这条命令从 Android 8.0 开始才有，Android 7.x 及更早的系统上根本没有它（在 Android 7.1 上实测报 `Unknown command`）。

**解决**：

- 本脚本针对 HyperOS（Android 14/15），上面有这条命令，不受影响。
- 老设备（Android 7.x 及更早）上如果必须恢复：改用 `pm disable-user` / `pm enable` 来停用/启用应用（可逆），不要直接卸载；实在需要恢复全部应用就恢复出厂设置。

**问题来源**：

- <https://github.com/0x192/universal-android-debloater/issues/491>
- <https://forum.fairphone.com/t/google-apps-keep-reinstalling-reactivating/53563?page=3>（同一报错出现在 Android 7.1 上）

## Q3：升到澎湃 OS 4.0 后，脚本里的系统应用全都卸不掉，是包名变了吗？

**现象**：在部分澎湃 OS 4.0（Android 17）版本上，`pm uninstall --user 0` 对测过的系统应用全部报：

```
Failure [only root can delete system app for a particular user]
```

连退而求其次的 `pm disable-user --user 0` 也报 `SecurityException: Cannot disable system packages.`。开着「USB 调试」和「USB 调试（安全设置）」也一样。用户自己装的、以及预装的非系统应用不受影响，仍能正常卸载。

**原因**：不是包名变了。`com.miui.msa.global`、`com.miui.analytics`、`com.xiaomi.glgm`、`com.miui.yellowpage`、`com.mobiletools.systemhelper` 在澎湃 OS 4.0 上仍是这些名字；变的是权限——这类版本不许 shell（UID 2000）卸载或停用系统应用。而且不是所有 4.0 都这样：国行小米 17 Pro Max（澎湃 OS 4.0.5.0）上有人实测 SystemHelper、Analytics 卸载成功；报全灭的是一台小米 18 Pro 的 OS4.0.3.0.XFRIDXM。所以先看自己这台的实际结果，不要只看大版本号下结论。

**解决**：卸不掉时可以改用「挂起」（suspend）。在上面那台全灭的机器上，`cmd package suspend --user 0 <包名>` 对 16 个测过的系统应用全部成功（含 MSA、Analytics、游戏中心、黄页），重启后仍生效；挂起的应用打不开、收不到广播，效果接近停用。恢复用：

```
adb shell cmd package suspend --user 0 com.miui.msa.global
adb shell cmd package unsuspend --user 0 com.miui.msa.global
```

注意：这条只在那一台机器、那一个版本上实测过，其他机型/版本是否同样可行未验证；本脚本目前仍是卸载路线，挂起需要自己手动逐个包执行。

**问题来源**：

- <https://github.com/samolego/Canta/issues/423>（澎湃 OS 4.0 系统应用拒绝卸载与 disable-user、suspend 可行，含实测包名单）
- <https://github.com/Eynnzerr/TelemetryCleaner/issues/31>（国行小米 17 Pro Max 澎湃 OS 4.0.5.0 上 SystemHelper、Analytics 卸载成功）
- <https://github.com/chokoketsu/SystemHelper-Remover/issues/1>（标题即「澎湃4.0此方式已经失效」，同为 only root 报错）
