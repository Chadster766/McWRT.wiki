##Progress
My untested hackjob if you're so inclined:
https://github.com/mmilburn/linux/commit/1878a702874d640af1e9d7f8c02a6cff47d16365

Don't try it unless you know what you're doing.  I've only confirmed it compiles.

## Scope of work
Here's the total changes made to the mwl8k driver to add support for the 8764:

[first commit](https://github.com/torvalds/linux/commit/d926dc7de89ca3caa550a393b2a00715acb744ea#diff-1122dfc645c5bf741eac0c306981acd2)

[second commit](https://github.com/torvalds/linux/commit/98929824eec490984e42ac9dc3b96f7f12033996#diff-1122dfc645c5bf741eac0c306981acd2)

The 8864 is closely related to the 8764 (according to my interpretation of the mrvl_wlan_v7drv code they use the same firmware).  Notice just how little of the driver was changed (it was mostly refactoring existing code).  Support for things like 80Mhz bands will have to be added, but wow, there's like nothing there...

I expect most of the work by the code in the "core" directory of the current driver to be already implemented by mac80211/cfg80211/nl80211 wireless API.

## mrvl_wlan_v7drv: looking at 88W8864 specific changes
Handy way to dump all the ifdefs:
```
for i in `find -type f`
do
ifdef="$(awk '/#ifdef SOC_W8864/,/#endif|^$/' $i)"
if [ -n "$ifdef" ]
then
echo $i:
echo $ifdef
fi
done
```

## mrvl_wlan_v7drv vs [wlan-smileplug](https://github.com/kmihelich/wlan-smileplug)

### Driver
```
diff -ubr ~/wlan-smileplug/driver driver | diffstat | grep -v ' 3' | grep -v 88W8764 | grep -v changed
 ap8xLnxApi.c   | 1229
 ap8xLnxDesc.c  |   23
 ap8xLnxDesc.h  |   13
 ap8xLnxFwcmd.c |  782
 ap8xLnxFwcmd.h |   25
 ap8xLnxFwdl.c  |   27
 ap8xLnxIntf.h  |  108
 ap8xLnxIoctl.h |   21
 ap8xLnxRecv.c  |   17
 ap8xLnxRegs.h  |   22
 ap8xLnxStat.c  |  130
 ap8xLnxVer.h   |   18
 ap8xLnxWlLog.c |    5
 ap8xLnxWlLog.h |    4
 ap8xLnxXmit.c  |  457
```

### Core
```
diff -ubr ~/wlan-smileplug/core core | diffstat | grep -v ' 3' | grep -v changed
 api/wlApi.h               |    9
 dbg/wldebug.c             |   45 ++-
 encr/AP/keyMgmt.c         |   19 +
 encr/STA/keyMgmtSta.c     |   49 ++-
 incl/IEEE_types.h         |  252 ++++++++++++++++-
 incl/StaDb.h              |   52 +++
 incl/bcngen.h             |    5
 incl/buildModes.h         |    8
 incl/dfs.h                |    5
 incl/ds.h                 |    5
 incl/event.h              |    7
 incl/hostcmd.h            |  264 +++++++++++++++---
 incl/keyMgmtCommon.h      |    7
 incl/linkmgt.h            |   23 -
 incl/macMgmtMlme.h        |   10
 incl/mlme.h               |   14
 incl/mlmeApi.h            |    8
 incl/mlmeSta.h            |    5
 incl/osif.h               |    6
 incl/qos.h                |   15 -
 incl/timer.h              |    5
 incl/wapi.h               |only
 incl/wl_hal.h             |   29 -
 incl/wl_macros.h          |    7
 incl/wl_mib.h             |   26 +
 incl/wldebug.h            |    7
 incl/wlmac.h              |    9
 incl/wltypes.h            |   22 +
 incl/wpa.h                |    4
 mgt/AP/StaDb.c            |  501 +++++++++++++++++++++++-----------
 mgt/AP/dfsSM.c            |   27 -
 mgt/AP/idList.c           |   26 +
 mgt/AP/macMgmtEvt.c       |   68 ++--
 mgt/AP/macMgmtMlme.c      |  674 +++++++++++++++++++++++++++++++++++++++++-----
 mgt/AP/macmgmtap.c        |   21 +
 mgt/AP/mlmeApi.c          |  132 ++++++---
 mgt/AP/mlmeAuth.c         |   21 +
 mgt/AP/smeMain.c          |   11
 mgt/STA/AssocSta_srv.c    |   47 +++
 mgt/STA/SyncSta_srv.c     |   50 ++-
 mgt/STA/child_srv.c       |    6
 mgt/STA/incl/station.h    |    5
 mgt/STA/macMgmtEvtSta.c   |   22 +
 mgt/STA/mlmeApiSta.c      |   93 +++++-
 mgt/STA/smeStateMgrSta.c  |   60 +++-
 mgt/STA/wlvmac.c          |    5
 mib/wl_mib.c              |   55 +++
 os/os_if.c                |    8
 wds/wds.c                 |   57 +++
 wlsys/autochannel.c       |   40 ++
 wlsys/bcngen.c            |  211 ++++++++++++++
 wlsys/ewb_packet.c        |   93 +++++-
 wlsys/linkmgt.c           |   26 +
 wlsys/packet.c            |  559 +++++++++++++++++++++++++++++++++-----
 wlsys/w81init.c           |    7
```