#Superseded by mwlwifi!
## TODO
* Figure out what AMPDU is all about
* Familiarize myself with mac80211
* VHT cap IE

## Reading materials
* http://www.rfwireless-world.com/Articles/WLAN_ac.html
* [802.11ac: A Survival Guide](http://shop.oreilly.com/product/0636920027768.do) [\[free online copy here\]](http://chimera.labs.oreilly.com/books/1234000001739/index.html) costs money, but a good, concise source of information.   Written by an engineer on the 802.11 working group.

* [The 802.11 subsystems – for kernel developers](https://www.kernel.org/doc/htmldocs/80211/) outdated, but better than nothing.
* http://lxr.free-electrons.com/source/include/net/mac80211.h


## Scope of work
Here's the total changes made to the mwl8k driver to add support for the 8764:

[first commit](https://github.com/torvalds/linux/commit/d926dc7de89ca3caa550a393b2a00715acb744ea#diff-1122dfc645c5bf741eac0c306981acd2)

[second commit](https://github.com/torvalds/linux/commit/98929824eec490984e42ac9dc3b96f7f12033996#diff-1122dfc645c5bf741eac0c306981acd2)

The 8864 is closely related to the 8764 (according to my interpretation of the mrvl_wlan_v7drv code they use the same firmware).  Notice just how little of the driver was changed (it was mostly refactoring existing code).  Support for things like 80Mhz bands will have to be added, but wow, there's like nothing there...

Most of the work done by the code in the "core" directory of the current driver is already implemented by mac80211/cfg80211/nl80211 in the kernel.  This is the reason why adding 8764 support to the mwl8k driver involved so few real changes.

##Why bother?
* It means no hacked up hostapd
* It would fix wifi status reporting: [jow wouldn't need to do this](https://forum.openwrt.org/viewtopic.php?pid=247986#p247986)
* No more blacklisting interfaces

##Important Files & Functions
Contains firmware command packet definitions:
wlan-v7/core/incl/hostcmd.h

Firmware command calls:
wlan-v7/driver/linux/ap8xLnxFwcmd.c

functions in ap8xLnxFwcmd.c with 8864 related changes:  

function|ap8x firmware command
--------|---------------------
wlFwSetRate|HostCmd_CMD_SET_FIXED_RATE
wlFwSetApBeacon|HostCmd_CMD_AP_BEACON
wlFwSetChannel|HostCmd_CMD_SET_RF_CHANNEL  
wlFwMultiBssApplySettings|FIXME
wlFwSetMaxTxPwr|HostCmd_ACT_GEN_SET and HostCmd_CMD_SET_REGION_POWER
wlFwSetRCcal|HostCmd_CMD_RC_CAL (probably not that important)  
wlFwGetTemp|HostCmd_CMD_GET_TEMP (probably not that important)  
wlFwSetVHTOpMode|HostCmd_FW_VHT_OP_MODE

##Firmware command mapping

Keep in mind, not all firmware commands are necessary for full functionality.  The 88W8764 works great with the current mwl8k firmware command set.

value|ap8x firmware command|mwl8k firmware command
-----|---------------------|----------------------
0x0000|HostCmd_CMD_NONE|MWL8K_CMD_GET
0x0001|HostCmd_CMD_CODE_DNLD|MWL8K_CMD_CODE_DNLD
0x0003|HostCmd_CMD_GET_HW_SPEC|MWL8K_CMD_GET_HW_SPEC
0x0004|HostCmd_CMD_SET_HW_SPEC|MWL8K_CMD_SET_HW_SPEC
0x0010|HostCmd_CMD_MAC_MULTICAST_ADR|MWL8K_CMD_MAC_MULTICAST_ADR
0x0014|HostCmd_CMD_802_11_GET_STAT|MWL8K_CMD_GET_STAT
0x0019|HostCmd_CMD_MAC_REG_ACCESS|not implemented
0x001a|HostCmd_CMD_BBP_REG_ACCESS|MWL8K_CMD_BBP_REG_ACCESS
0x001b|HostCmd_CMD_RF_REG_ACCESS|not implemented
0x001c|HostCmd_CMD_802_11_RADIO_CONTROL|MWL8K_CMD_RADIO_CONTROL
0x001d|HostCmd_CMD_MEM_ADDR_ACCESS|not implemented
0x001e|HostCmd_CMD_802_11_RF_TX_POWER|MWL8K_CMD_RF_TX_POWER
0x001f|HostCmd_CMD_802_11_TX_POWER|MWL8K_CMD_TX_POWER
0x0020|HostCmd_CMD_802_11_RF_ANTENNA|MWL8K_CMD_RF_ANTENNA
0x002A|HostCmd_CMD_DUTY_CYCLE_TEST|not implemented
0x0031|HostCmd_CMD_SET_BA_PARAMS|not implemented
0x0032|HostCmd_CMD_SET_CFP|not implemented
0x0033|HostCmd_CMD_SET_HCCA|not implemented
0x0034|HostCmd_CMD_SET_MEDIUM_TIME|not implemented
0x0040|HostCmd_CMD_MFG_COMMAND|not implemented
0x0050|HostCmd_CMD_BROADCAST_SSID_ENABLE|not implemented
0x0100|HostCmd_CMD_SET_BEACON|MWL8K_CMD_SET_BEACON
0x0107|HostCmd_CMD_SET_PRE_SCAN|MWL8K_CMD_SET_PRE_SCAN
0x0108|HostCmd_CMD_SET_POST_SCAN|MWL8K_CMD_SET_POST_SCAN
0x010a|HostCmd_CMD_SET_RF_CHANNEL|MWL8K_CMD_SET_RF_CHANNEL
0x010c|HostCmd_CMD_SET_SENDPSPOLL|not implemented
0x010d|HostCmd_CMD_SET_AID|MWL8K_CMD_SET_AID
0x010e|HostCmd_CMD_SET_INFRA_MODE|not implemented
0x010f|HostCmd_CMD_SET_G_PROTECT_FLAG|not implemented
0x0110|HostCmd_CMD_SET_RATE|MWL8K_CMD_SET_RATE
0x0111|HostCmd_CMD_SET_FINALIZE_JOIN|MWL8K_CMD_SET_FINALIZE_JOIN
0x0113|HostCmd_CMD_802_11_RTS_THSD|MWL8K_CMD_RTS_THRESHOLD
0x0114|HostCmd_CMD_802_11_SET_SLOT|MWL8K_CMD_SET_SLOT
0x0115|HostCmd_CMD_SET_EDCA_PARAMS|MWL8K_CMD_SET_EDCA_PARAMS
0x0116|HostCmd_CMD_802_11_BOOST_MODE|not implemented
0x0118|HostCmd_CMD_PARENT_TSF|not implemented
0x0119|HostCmd_CMD_RPI_DENSITY|not implemented
0x011A|HostCmd_CMD_CCA_BUSY_FRACTION|not implemented
0x011b|HostCmd_CMD_LED_GET_STATE|not implemented
0x011c|HostCmd_CMD_LED_SET_STATE|not implemented
0x011d|HostCmd_CMD_STOP_BEACON|not implemented
0x0120|HostCmd_CMD_802_11H_DETECT_RADAR|not implemented
0x0121|HostCmd_CMD_802_11H_QUERY_DETECT_INFO|not implemented
0x0122|HostCmd_CMD_802_11_RF_TX_POWER_REAL|not implemented
0x0123|HostCmd_CMD_SET_WMM_MODE|MWL8K_CMD_SET_WMM_MODE
0x0124|HostCmd_CMD_HT_GUARD_INTERVAL|not implemented
0x0125|HostCmd_CMD_MIMO_CONFIG|MWL8K_CMD_MIMO_CONFIG
0x0126|HostCmd_CMD_SET_FIXED_RATE|MWL8K_CMD_USE_FIXED_RATE
0x0127|HostCmd_CMD_SET_IES|not implemented
0x0128|HostCmd_CMD_SET_REGION_POWER|not implemented
0x0129|HostCmd_CMD_SET_LINKADAPT_CS_MODE|not implemented
0x0140|HostCmd_CMD_HT_GF_MODE|not implemented
0x0141|HostCmd_CMD_HT_TX_STBC|not implemented
0x01ff|HostCmd_CMD_SET_PASSTHRU|not implemented
0x0201|HostCmd_CMD_SET_EAPOL_START|not implemented
0x0202|HostCmd_CMD_SET_MAC_ADDR|MWL8K_CMD_SET_MAC_ADDR
0x0203|HostCmd_CMD_SET_RATE_ADAPT_MODE|MWL8K_CMD_SET_RATEADAPT_MODE
0x0204|HostCmd_CMD_GET_NOISE_LEVEL|not implemented
0x0205|HostCmd_CMD_GET_WATCHDOG_BITMAP|MWL8K_CMD_GET_WATCHDOG_BITMAP
0x0206|HostCmd_CMD_DEL_MAC_ADDR|MWL8K_CMD_DEL_MAC_ADDR
0x0fff|HostCmd_CMD_LED_SET_INFORMATION|not implemented
0x1100|HostCmd_CMD_BSS_START|MWL8K_CMD_BSS_START
0x1101|HostCmd_CMD_AP_BEACON|not implemented
0x1102|HostCmd_CMD_UPDATE_PROBE|not implemented
0x1103|HostCmd_CMD_UPDATE_TIM|not implemented
0x1110|HostCmd_CMD_WDS_ENABLE|not implemented
0x1112|HostCmd_CMD_SET_KEEP_ALIVE|not implemented
0x1113|HostCmd_CMD_SET_BURST_MODE|not implemented
0x1114|HostCmd_CMD_SET_APMODE|not implemented
0x1117|HostCmd_CMD_AP_SCAN_FINISH|not implemented
0x1118|HostCmd_CMD_AP_BURST_MODE|not implemented
0x1119|HostCmd_CMD_AP_SET_STANDBY|not implemented
0x1120|HostCmd_CMD_GET_HW_CAPABILITY|not implemented
0x1121|HostCmd_CMD_SET_SWITCH_CHANNEL|not implemented
0x1122|HostCmd_CMD_UPDATE_ENCRYPTION|MWL8K_CMD_UPDATE_ENCRYPTION
0x1123|HostCmd_CMD_UPDATE_STADB|MWL8K_CMD_UPDATE_STADB
0x1124|HostCmd_CMD_SET_LOOPBACK_MODE|not implemented
0x1125|HostCmd_CMD_BASTREAM|MWL8K_CMD_BASTREAM
0x1126|HostCmd_CMD_SET_RIFS|not implemented
0x1128|HostCmd_CMD_SET_SPECTRUM_MGMT|not implemented
0x1129|HostCmd_CMD_SET_POWER_CONSTRAINT|not implemented
0x1130|HostCmd_CMD_SET_COUNTRY_CODE|not implemented
0x1131|HostCmd_CMD_SET_N_PROTECT_FLAG|not implemented
0x1132|HostCmd_CMD_SET_N_PROTECT_OPMODE|not implemented
0x1133|HostCmd_CMD_SET_OPTIMIZATION_LEVEL|not implemented
0x1134|HostCmd_CMD_GET_CALTABLE|not implemented
0x1135|HostCmd_CMD_SET_MIMOPSHT|not implemented
0x1136|HostCmd_CMD_SET_WSC_IE|not implemented
0x1137|HostCmd_CMD_GET_RATETABLE|not implemented
0x1138|HostCmd_CMD_GET_BEACON|not implemented
0x1139|HostCmd_CMD_SET_REGION_CODE|not implemented
0x1140|HostCmd_CMD_SET_POWERSAVESTATION|not implemented
0x1141|HostCmd_CMD_SET_TIM|not implemented
0x1142|HostCmd_CMD_GET_TIM|not implemented
0x1143|HostCmd_CMD_GET_SEQNO|not implemented
0x1144|HostCmd_CMD_SET_RXPATHOPT|not implemented
0x1148|HostCmd_CMD_FW_FLUSH_TIMER|not implemented
0x1149|HostCmd_CMD_SET_11N_20_40_CHANNEL_SWITCH|not implemented
0x1150|HostCmd_CMD_SET_CDD|not implemented
0x1151|HostCmd_CMD_SET_BF|not implemented
0x1152|HostCmd_CMD_SET_NOACK|not implemented
0x1153|HostCmd_CMD_SET_NOSTEER|not implemented
0x1154|HostCmd_CMD_SET_TXHOP|not implemented
0x1155|HostCmd_CMD_SET_BFTYPE|not implemented
0x1156|HostCmd_CMD_SET_SPECTRAL_ANALYSIS|not implemented
0x1157|HostCmd_CMD_CAU_REG_ACCESS|not implemented
0x1158|HostCmd_CMD_RC_CAL|not implemented
0x1159|HostCmd_CMD_GET_TEMP|not implemented
0x1160|HostCmd_CMD_GET_QUEUE_STATS|not implemented
0x1161|HostCmd_CMD_RESET_QUEUE_STATS|not implemented
0x1162|HostCmd_CMD_QSTATS_SET_SA|not implemented
0x1163|HostCmd_CMD_SET_BW_SIGNALLING|not implemented
0x1164|HostCmd_CMD_GET_CONSEC_TXFAIL_ADDR|not implemented
0x1165|HostCmd_CMD_SET_TXFAILLIMIT|not implemented
0x1166|HostCmd_CMD_GET_TXFAILLIMIT|not implemented
0x1167|HostCmd_CMD_SET_WAPI_IE|not implemented
0x1168|HostCmd_CMD_SET_VHT_OP_MODE|not implemented
0x1169|HostCmd_CMD_LED_CTRL|not implemented
0x2000|HostCmd_CMD_TEST_SET_RATE_TABLE|not implemented

## Changed firmware command packets

```C
typedef PACK_START struct tagChnFlags11ac
{
        UINT32  FreqBand: 6;//bit0=1: 2.4GHz,bit1=1: 4.9GHz,bit2=1: 5GHz,bit3=1: 5.2GHz,
        UINT32  ChnlWidth: 5;//bit6=1:10MHz, bit7=1:20MHz, bit8=1:40MHz
        UINT32  ActPrimary: 3;//000: 1st 20MHz chan, 001:2nd 20MHz chan, 011:3rd 20MHz chan, 100:4th 20MHz chan
        UINT32  Reserved: 18;
} CHNL_FLAGS_11AC, *PCHNL_FLAGS_11AC;
#endif

typedef PACK_START struct tagChnFlags
{
        UINT32  FreqBand: 6;//bit0=1: 2.4GHz,bit1=1: 4.9GHz,bit2=1: 5GHz,bit3=1: 5.2GHz,
        UINT32  ChnlWidth: 5;//bit6=1:10MHz, bit7=1:20MHz, bit8=1:40MHz
        UINT32  ExtChnlOffset: 2;//00: no extension, 01:above, 11:below
        UINT32  Reserved: 19;
} CHNL_FLAGS, *PCHNL_FLAGS;

//          Define data structure for HostCmd_CMD_802_11_RF_CHANNEL
typedef PACK_START struct tagHostCmd_FW_RF_CHANNEL {
        FWCmdHdr    CmdHdr;
        UINT16      Action;
        UINT8       CurrentChannel;
#ifdef SOC_W8864
        CHNL_FLAGS_11AC ChannelFlags;
#else
        CHNL_FLAGS      ChannelFlags;
#endif
        /*UINT8        initRateTable;  *//* un-used field in current FW */
} PACK_END HostCmd_FW_SET_RF_CHANNEL, *PHostCmd_FW_SET_RF_CHANNEL;
```

```C
typedef PACK_START struct tagHostCmd_FW_GET_RATETABLE
{
        FWCmdHdr    CmdHdr;
        UINT8       Addr[6];
        #ifdef SOC_W8864
        UINT32     SortedRatesIndexMap[2*RATE_ADAPT_MAX_SUPPORTED_RATES];               //Multiply 2 because 2 DWORD in rate info
        #else
        UINT32     SortedRatesIndexMap[RATE_ADAPT_MAX_SUPPORTED_RATES];
        #endif
} PACK_END HostCmd_FW_GET_RATETABLE, *PHostCmd_FW_GET_RATETABLE;
```

## mrvl_wlan_v7drv: looking at 88W8864 specific changes
Handy way to dump all the ifdefs (assuming you're in the wlanv7 dir):
```bash
for i in `find -type f`
do
ifdef="$(awk '/SOC_W8864/,/#endif|^$/' $i)"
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