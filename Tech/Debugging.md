
Story checkpoints and the contract for mission-local debug functions are documented in [[Story Debug API]].

Enabling `PrintDebugNpc` logs:
- `toggle debug`
- `set debugfocus` when NPC focused
- `set debugchannel 6, 7, 8`

Channels:
```
const int   PD_TA_FRAME                 = 1;
const int   PD_TA_LOOP                  = 2;
const int   PD_TA_CHECK                 = 3;
const int   PD_TA_DETAIL                = 4;

const int   PD_ZS_FRAME                 = 6;
const int   PD_ZS_LOOP                  = 7;
const int   PD_ZS_CHECK                 = 8;
const int   PD_ZS_DETAIL                = 9;

const int   PD_MST_FRAME                = 11;
const int   PD_MST_LOOP                 = 12;
const int   PD_MST_CHECK                = 13;
const int   PD_MST_DETAIL               = 14;

const int   PD_ORC_FRAME                = 16;
const int   PD_ORC_LOOP                 = 17;
const int   PD_ORC_CHECK                = 18;
const int   PD_ORC_DETAIL               = 19;

const int   PD_MISSION                  = 21;
const int   PD_CUTSCENE                 = 22;
const int   PD_SPELL                    = 23;
const int   PD_ITEM_MOBSI               = 24;

const int   PD_MAGIC                    = 25;
```
