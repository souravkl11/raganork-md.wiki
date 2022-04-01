## Command formats
**Poll** .poll question/Do you love me?,button/Tap me!,option/Yeah 😘,option/Nope 😏

**Osend** .osend jid;image;image;target_link;text;text (_Any links can be used as target link_)

**Usend** .usend jid;image;image;target_link;text;text;text (_Target link only for media previews_)

**Obc** .obc bc_name;image;image;media_target_link;text;text;text (_For bc_name, you must create broadcast lists first!_)

## Creating broadcast lists
For creating broadcast lists, you must provide a list of jids and a name. You can get complete jids by using **.getjids group** or **pm**
**.newbc** Name,jid jid jid jid.... (_Use this name for obc and bc_)