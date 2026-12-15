# Daewoo Android TV 11 on Vestel Cosmos170

[Hardware profile](tv.json) · [Package template](debloat.txt) · [Four-slot dock](config.json)

One TV, one session, several reboots with CleanYourTV revision `30b33f18`. The retail
model number was unavailable. The TV identified itself as `Android TV`. These notes
record what survived a restart. Longer-term stability and a full restore remain untested.

## Match the firmware first

The [Daewoo 50DM62UA example](../../../examples/daewoo-50dm62ua-finch/debloat.txt)
uses Android 14 and `finch`. The [Toshiba Cosmos example](../../../examples/toshiba-cosmos-android-tv/debloat.txt)
shares this set's board family, device codename and firmware build. Its product name
differs. Check these values and the installed packages before borrowing either list.

| Property | Tested value |
|---|---|
| `ro.product.board` | `Cosmos170` |
| `ro.product.device` | `yeoksam` |
| `ro.product.name` | `Alp` |
| `ro.board.platform` | `m7322` |
| `ro.build.display.id` | `RTOC.251019.001` |
| `ro.build.version.sdk` | `30` |
| `ro.config.low_ram` | `true` |

## Connect and capture the starting state

Follow the [setup and safety steps](../../../PROMPT.md) first. On this Wi-Fi
set, enabling USB debugging exposed ADB on TCP 5555. The phone remote advertised
`_androidtvremote2._tcp` on TCP 6466. They serve separate purposes.

On macOS both the ADB daemon and Python client reported `No route to host`
while a direct TCP connection worked. A temporary loopback-only relay and the
[native ADB backend](../../../tools/native-adb.md) worked here. For another Mac,
check Local Network access first. Use the [relay guide](../../../tools/relay.md)
from a terminal that can actually reach the TV. Select the authorized endpoint
with `ANDROID_SERIAL`. For a direct connection export `TV_HOST=<tv ip>` using the
actual address. For a relay export `TV_HOST` and `TV_PORT` as in the relay guide.

From the checkout root, with the intended TV selected, run these read-only checks.
Confirm the board and build before proceeding. Keep the output private.

```sh
set -e
umask 077
adb devices
adb shell getprop ro.product.device
adb shell getprop ro.build.display.id
mkdir -p backup
snapshot=$(mktemp -d backup/cosmos170.XXXXXX)
adb shell getprop > "$snapshot/properties.txt"
adb shell pm list packages > "$snapshot/packages.txt"
adb shell pm list packages -d > "$snapshot/before.txt"
for ns in system secure global; do
  adb shell settings list "$ns" > "$snapshot/$ns.txt"
done
adb shell dumpsys tv_input > "$snapshot/inputs.txt"
adb shell cmd package resolve-activity --brief \
  -a android.intent.action.MAIN -c android.intent.category.HOME > "$snapshot/home.txt"
```

Connect a phone and try Right, Left and Home before changing the TV. Keep
`com.google.android.tv.remote.service` enabled. Keep the Vestel key controller,
remote updater and firmware service patch, MediaTek TV middleware, Bluetooth,
keyboard, Play services and the TV input stack intact.

## Choose a batch and keep its undo record

Every candidate in [debloat.txt](debloat.txt) is commented out. The original run
included owner-specific choices omitted here. In the same shell set
`LIST="$snapshot/batch-01.txt"`. Create that file with only reviewed package names,
one per line. Use a new filename for each batch. Inspect unfamiliar services with
`adb shell dumpsys package` followed by the package name. Never launch factory tools.

Run `tools/disable.sh "$LIST"` after reviewing the file. Check the disabled list
and capture Home between batches. To undo a batch, use
`tools/restore.sh "$LIST"`. Undo later batches first.
The recorded Home can differ between batches taken before and after the launcher switch.

Archive the entire snapshot directory with its matching records from
`~/.cleanyourtv/` in private storage. [Recovery](../../../docs/restore.md) depends
on the connection address and absolute list path. Record both privately, especially
when using a relay. Keep a separate snapshot per TV. Check the plan with
`tools/venv/bin/python -I tools/recovery.py --commands "$LIST"` before restoring.
Stop if the record is missing or the plan targets the wrong Home.

## Hand over Home

The local build used JDK 17, SDK platform 34 and Build Tools 34.0.0.
The stock launcher had priority 2, CleanYourTV 0 and Settings fallback -1000.
Setting the preferred Home returned `Success`, yet pressing Home reopened the stock
activity. Check the actual focus as well as the resolved component.

```sh
adb shell cmd package resolve-activity --brief \
  -a android.intent.action.MAIN -c android.intent.category.HOME
adb shell input keyevent HOME
sleep 2
adb shell dumpsys activity activities | grep mFocusedApp
```

The [guarded installer](../../../launcher/build-and-install.sh) started the replacement,
disabled the stock handler, reapplied Home and verified resolution. After a reboot,
Home opened `com.gathin.tvhome/.MainActivity`. Leave stock Home out of cleanup lists.

The tested build customized the dock in [config.xml](../../../launcher/app/src/main/res/values/config.xml).
The [JSON template](config.json) is a portable alternative that has not been pushed to this set.
It pins Live TV and lets the grid fill the remaining slots. For a fixed order, put
three installed package names before Live TV in `dock_apps`. Keep Live TV out of
`hidden_apps`. The [theme tool](../../../themes/README.md) replaces the current overlay,
so save any existing customization before trying it.

```sh
tools/theme.sh docs/devices/daewoo-cosmos170-yeoksam
```

To remove the overlay later, run `tools/theme.sh --reset`. This restores the
built-in layout. Reapply the saved customization to recover a previous overlay.

## Verify after a restart

- Wait at least 15 seconds after the last disable, sync and restart. Reconnect
  and compare `adb shell pm list packages -d` with the original and last batch.
  The tested set retained all changes. One boot selected another saved Wi-Fi
  network. Check the network before diagnosing a failed boot or lost pairing.
- Press Home and verify focus again. Close and reopen the phone remote,
  reconnect and press Right and Home. Both worked after the second cleanup.
  After the last restart the service was running and TCP 6466 accepted connections.
- Compare the input IDs in `adb shell dumpsys tv_input` with the snapshot.
  Four HDMI and two tuner registrations survived. Two software preview/playback
  inputs disappeared with their parent application. Test a real signal on each
  source you use. Registration alone does not establish playback.
- Run `tools/venv/bin/python -I tools/privacy.py` for a read-only audit.
  The catalogue found no known automatic content recognition client. The
  package dump for Partner Setup showed a first-use attribution receiver.
  That change survived its own reboot. Microphone history cannot establish
  what audio left the set. DNS settings stayed unchanged.
- Switch off wireless, network and USB debugging, revoke debugging authorizations
  and stop any relay. Follow the [closing checks](../../../PROMPT.md) for all
  enabled ports. Run `python3 tools/adb-closed.py <tv ip>` against the TV directly
  after the final restart. A timeout or routing error is inconclusive. On this
  set a direct TCP check returned connection refused on 5555 while the phone
  remote port still answered.
