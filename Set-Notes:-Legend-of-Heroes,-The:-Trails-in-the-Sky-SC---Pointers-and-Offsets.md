Pointer used in battle: 0xa6d900<br><br>

### General Battle Offsets

| Description | Offset |
|---|---|
| Earth Sepith gained | +10A6388 |
| Water Sepith gained | +10A638A |
| Fire Sepith gained | +10A638C |
| Wind Sepith gained | +10A638E |
| Time Sepith gained | +10A6390 |
| Space Sepith gained | +10A6392 |
| Mirage Sepith gained | +10A6394 |
| Item Gained | +10A6396 |
| Item Gained Qty | +10A6398 |
| Second Item Gained | +10A639A |
| Second Item Gained Qty | +10A639C |
| Third Item Gained | +10A639E |
| Third Item Gained Qty | +10A63A0 |
| Fourth Item Gained | +10A63A2 |
| Fourth Item Gained Qty | +10A63A4 |
| Number of Characters in Current Chain Craft | +10A7CE4 |
| Position Doing Chain Craft | +10A7CE6 |
| Position of Chain Craft Partner 1 | +10A7CE8 |
| Position of Chain Craft Partner 2 | +10A7CEA |
| Position of Chain Craft Partner 3 | +10A7CEC |
| Turn Number of Current Battle | +10A7CF8 |
| Enemy 1 ID | +10A7D8C |
| Enemy 2 ID | +10A7D90 |
| Enemy 3 ID | +10A7D94 |
| Enemy 4 ID | +10A7D98 |
| Enemy 5 ID | +10A7D9C |
| Enemy 6 ID | +10A7Da0 |
| Enemy 7 ID | +10A7Da4 |
| Enemy 8 ID | +10A7Da8 |
| Current Arts Being Cast | +10AB2CC |

### Party Positions (0x00-0x03)

| Description | Party Position 1 Offset | Party Position 2 Offset | Party Position 3 Offset | Party Position 4 Offset |
|---|---|---|---|---|
| Current Action<br><sub>0x02 - Moving<br>0x03 - Getting Hit<br>0x05 - Attacking<br>0x06 - Preparing to cast arts<br>0x07 - Casting arts<br>0x08 - Preparing to use Craft<br>0x09 - Using craft<br>0x0a - S-Craft<br>0x0b - Using item<br>0x0c - Knocked Out/Killed<br>0x0d - Self-Destruct<br>0x0e - Chain Craft<br>0x15 - Fleeing from battle<br>0x18 - Ending turn</sub> | +1004C50 | +1007054 | +1009458 | +100B85C |
| Command Selected<br><sub>0x00 - Attack<br>0x01 - Move<br>0x02 - Art<br>0x03 - Craft<br>0x05 - Item</sub> | +1004C56 | +100705A | +100945E | +100B862 |
| Art/Craft Selected<br><sub>[Modifiers](https://github.com/televandalist/retroachievements/wiki/Set-Notes:-Legend-of-Heroes,-The:-Trails-in-the-Sky-SC#art-modifiers)</sub> | +1004C62 | +1007066 | +100946A | +100B86E |
| Selected Target | +1004C8A | +100708E | +1009492 | +100B896 |
| Target 1 | +1004C8E | +1007092 | +1009496 | +100B89A |
| Target 2 | +1004C90 | +1007094 | +1009498 | +100B89C |
| Target 3 | +1004C92 | +1007096 | +100949A | +100B89E |
| Target 4 | +1004C94 | +1007098 | +100949C | +100B8A0 |
| Target 5 | +1004C96 | +100709A | +100949E | +100B8A2 |
| Target 6 | +1004C98 | +100709C | +10094A0 | +100B8A4 |
| Target 7 | +1004C9A | +100709E | +10094A2 | +100B8A6 |
| Target 8 | +1004C9C | +10070A0 | +10094A4 | +100B8A8 |
| Target 9 | +1004C9E | +10070A2 | +10094A6 | +100B8AA |
| Target 10 | +1004CA0 | +10070A4 | +10094A8 | +100B8AC |
| Target 11 | +1004CA2 | +10070A6 | +10094AA | +100B8AE |
| Target 12 | +1004CA4 | +10070A8 | +10094AC | +100B8B0 |
| Target 13 | +1004CA6 | +10070AA | +10094AE | +100B8B2 |
| Target 14 | +1004CA8 | +10070AC | +10094B0 | +100B8B4 |
| Target 15 | +1004CAA | +10070AE | +10094B2 | +100B8B6 |
| Target 16 | +1004CAC | +10070B0 | +10094B4 | +100B8B8 |
| Status<br><sub>0x00 - Not defeated<br>0x01 - Defeated</sub> | +1004CE9 | +10070ED | +10094F1 | +100B8F5 |
| Turn Active<br><sub>0x00 - No<br>0x01 - Yes</sub> | +1004CFC | +1007100 | +1009504 | +100B908 |
| Max HP | +1004D48 | +100714C | +1009550 | +100B954 |
| Current HP | +1004D4C | +1007150 | +1009554 | +100B958 |
| Max EP | +1004D50 | +1007154 | +1009558 | +100B95C |
| Current EP | +1004D52 | +1007156 | +100955A | +100B95E |
| Current CP | +1004D54 | +1007158 | +100955C | +100B960 |
| Current EXP | +1004D58 | +100715C | +1009560 | +100B964 |
| Status Effect<br><sub>bit0 - Poison<br>bit1 - Frozen<br>bit2 - Petrified<br>bit3 - Sleep<br>bit4 - Mute<br>bit5 - Blind<br>bit6 - Seal<br>bit7 - Confuse</sub>| +1004D78 | +100717C | +1009580 | +100B984 |
| Status Effect<br><sub>bit0 - Faint<br>bit1 - Deathblow<br>bit2 - DEF down<br>bit3 - Rage<br>bit4 - Art Guard<br>bit5 - Craft Guard<br>bit6 - MOV up<br>bit7 - MOV down</sub>| +1004D79 | +100717D | +1009581 | +100B985 |
| Status Effect<br><sub>bit0 - STR Up<br>bit1 - STR Down<br>bit2 - DEF Up<br>bit3 - DEF up<br>bit4 - SPD up<br>bit5 - SPD down<br>bit6 - ADF up<br>bit7 - ADF down</sub>| +1004D7A | +100717E | +1009582 | +100B986 |
| Status Effect<br><sub>bit0 - AGL up<br>bit1 - AGL down<br>bit2 - Immunity<br>bit3 - Suspension<br>bit4 - Morph<br>bit7 - K.O.</sub>| +1004D7B | +100717F | +1009583 | +100B987 |

### NPC Positions (0x04-0x07)
| Description | NPC Position 1 Offset | NPC Position 2 Offset | NPC Position 3 Offset | NPC Position 4 Offset |
|---|---|---|---|---|
| Current Action<br><sub>0x02 - Moving<br>0x03 - Getting Hit<br>0x05 - Attacking<br>0x06 - Preparing to cast arts<br>0x07 - Casting arts<br>0x08 - Preparing to use Craft<br>0x09 - Using craft<br>0x0a - S-Craft<br>0x0b - Using item<br>0x0c - Knocked Out/Killed<br>0x0d - Self-Destruct<br>0x0e - Chain Craft<br>0x15 - Fleeing from battle<br>0x18 - Ending turn</sub> | +100DC60 |	1010064 |	1012468 | +101486C |
| Command Selected<br><sub>0x00 - Attack<br>0x01 - Move<br>0x02 - Art<br>0x03 - Craft<br>0x05 - Item</sub> | +100DC66 | +101006A | +101246E |	1014872 |
| Art/Craft Selected<br><sub>[Modifiers](https://github.com/televandalist/retroachievements/wiki/Set-Notes:-Legend-of-Heroes,-The:-Trails-in-the-Sky-SC#art-modifiers)</sub> | +100DC72 |	1010076 | +101247A | +101487E |
| Selected Target | +100DC9A | +101009E | +10124A2 | +10148A6 |
| Target 1 | +100DC9E | +10100A2 | +10124A6 | +10148AA |
| Target 2 | +100DCA0 | +10100A4 | +10124A8 | +10148AC |
| Target 3 | +100DCA2 | +10100A6 | +10124AA | +10148AE |
| Target 4 | +100DCA4 | +10100A8 | +10124AC | +10148B0 |
| Target 5 | +100DCA6 | +10100AA | +10124AE | +10148B2 |
| Target 6 | +100DCA8 | +10100AC | +10124B0 | +10148B4 |
| Target 7 | +100DCAA | +10100AE | +10124B2 | +10148B6 |
| Target 8 | +100DCAC | +10100B0 | +10124B4 | +10148B8 |
| Target 9 | +100DCAE | +10100B2 | +10124B6 | +10148BA |
| Target 10 | +100DCB0 | +10100B4 | +10124B8 | +10148BC |
| Target 11 | +100DCB2 | +10100B6 | +10124BA | +10148BE |
| Target 12 | +100DCB4 | +10100B8 | +10124BC | +10148C0 |
| Target 13 | +100DCB6 | +10100BA | +10124BE | +10148C2 |
| Target 14 | +100DCB8 | +10100BC | +10124C0 | +10148C4 |
| Target 15 | +100DCBA | +10100BE | +10124C2 | +10148C6 |
| Target 16 | +100DCBC | +10100C0 | +10124C4 | +10148C8 |
| Status<br><sub>0x00 - Not defeated<br>0x01 - Defeated</sub> | +100DCF9 | +10100FD | +1012501 | +1014905 |
| Turn Active<br><sub>0x00 - No<br>0x01 - Yes</sub> | +100DD0C | +1010110 | +1012514 | +1014918 |
| Max HP | +100DD58 | +101015C | +1012560 | +1014964 |
| Current HP | +100DD5C | +1010160 | +1012564 | +1014968 |
| Max EP | +100DD60 | +1010164 | +1012568 | +101496C |
| Current EP | +100DD62 | +1010166 | +101256A | +101496E |
| Current CP | +100DD64 | +1010168 | +101256C | +1014970 |
| Current EXP | +100DD68 | +101016C | +1012570 | +1014974 |
| Status Effect<br><sub>bit0 - Poison<br>bit1 - Frozen<br>bit2 - Petrified<br>bit3 - Sleep<br>bit4 - Mute<br>bit5 - Blind<br>bit6 - Seal<br>bit7 - Confuse</sub>| +100DD88 | +101018C | +1012590 | +1014994 |
| Status Effect<br><sub>bit0 - Faint<br>bit1 - Deathblow<br>bit2 - DEF down<br>bit3 - Rage<br>bit4 - Art Guard<br>bit5 - Craft Guard<br>bit6 - MOV up<br>bit7 - MOV down</sub>| +100DD89 | +101018D | +1012591 | +1014995 |
| Status Effect<br><sub>bit0 - STR Up<br>bit1 - STR Down<br>bit2 - DEF Up<br>bit3 - DEF up<br>bit4 - SPD up<br>bit5 - SPD down<br>bit6 - ADF up<br>bit7 - ADF down</sub>| +100DD8A | +101018E | +1012592 | +1014996 |
| Status Effect<br><sub>bit0 - AGL up<br>bit1 - AGL down<br>bit2 - Immunity<br>bit3 - Suspension<br>bit4 - Morph<br>bit7 - K.O.</sub>| +100DD8B | +101018F | +1012593 | +1014997 |

### Enemy Positions (0x08-0x0F)

| Description | Enemy Position 1 Offset | Enemy Position 2 Offset | Enemy Position 3 Offset | Enemy Position 4 Offset | Enemy Position 5 Offset | Enemy Position 6 Offset | Enemy Position 7 Offset | Enemy Position 8 Offset |
|---|---|---|---|---|---|---|---|---|
| Current Action<br><sub>0x02 - Moving<br>0x03 - Getting Hit<br>0x05 - Attacking<br>0x06 - Preparing to cast arts<br>0x07 - Casting arts<br>0x08 - Preparing to use Craft<br>0x09 - Using craft<br>0x0a - S-Craft<br>0x0b - Using item<br>0x0c - Knocked Out/Killed<br>0x0d - Self-Destruct<br>0x0e - Chain Craft<br>0x15 - Fleeing from battle<br>0x18 - Ending turn</sub> | +1016C70 | +1019074 | +101B478 | +101D87C | +101FC80 | +1022084 | +1024488 | +102688C |
| Command Selected<br><sub>0x00 - Attack<br>0x01 - Move<br>0x02 - Art<br>0x03 - Craft<br>0x05 - Item</sub> | +1016C76 | +101907A | +101B47E | +101D882 | +101FC86 | +102208A | +102448E | +1026892 |
| Art/Craft Selected<br><sub>[Modifiers](https://github.com/televandalist/retroachievements/wiki/Set-Notes:-Legend-of-Heroes,-The:-Trails-in-the-Sky-SC#art-modifiers)</sub> | +1016C82 | +1019086 | +101B48A | +101D88E | +101FC92 | +1022096 | +102449A | +102689E |
| Selected Target | +1016CAA | +10190AE | +101B4B2 | +101D8B6 | +101FCBA | +10220BE | +10244C2 | +10268C6 |
| Target 1 | +1016CAE | +10190B2 | +101B4B6 | +101D8BA | +101FCBE | +10220C2 | +10244C6 | +10268CA |
| Target 2 | +1016CB0 | +10190B4 | +101B4B8 | +101D8BC | +101FCC0 | +10220C4 | +10244C8 | +10268CC |
| Target 3 | +1016CB2 | +10190B6 | +101B4BA | +101D8BE | +101FCC2 | +10220C6 | +10244CA | +10268CE |
| Target 4 | +1016CB4 | +10190B8 | +101B4BC | +101D8C0 | +101FCC4 | +10220C8 | +10244CC | +10268D0 |
| Target 5 | +1016CB6 | +10190BA | +101B4BE | +101D8C2 | +101FCC6 | +10220CA | +10244CE | +10268D2 |
| Target 6 | +1016CB8 | +10190BC | +101B4C0 | +101D8C4 | +101FCC8 | +10220CC | +10244D0 | +10268D4 |
| Target 7 | +1016CBA | +10190BE | +101B4C2 | +101D8C6 | +101FCCA | +10220CE | +10244D2 | +10268D6 |
| Target 8 | +1016CBC | +10190C0 | +101B4C4 | +101D8C8 | +101FCCC | +10220D0 | +10244D4 | +10268D8 |
| Target 9 | +1016CBE | +10190C2 | +101B4C6 | +101D8CA | +101FCCE | +10220D2 | +10244D6 | +10268DA |
| Target 10 | +1016CC0 | +10190C4 | +101B4C8 | +101D8CC | +101FCD0 | +10220D4 | +10244D8 | +10268DC |
| Target 11 | +1016CC2 | +10190C6 | +101B4CA | +101D8CE | +101FCD2 | +10220D6 | +10244DA | +10268DE |
| Target 12 | +1016CC4 | +10190C8 | +101B4CC | +101D8D0 | +101FCD4 | +10220D8 | +10244DC | +10268E0 |
| Target 13 | +1016CC6 | +10190CA | +101B4CE | +101D8D2 | +101FCD6 | +10220DA | +10244DE | +10268E2 |
| Target 14 | +1016CC8 | +10190CC | +101B4D0 | +101D8D4 | +101FCD8 | +10220DC | +10244E0 | +10268E4 |
| Target 15 | +1016CCA | +10190CE | +101B4D2 | +101D8D6 | +101FCDA | +10220DE | +10244E2 | +10268E6 |
| Target 16 | +1016CCC | +10190D0 | +101B4D4 | +101D8D8 | +101FCDC | +10220E0 | +10244E4 | +10268E8 |
| Status<br><sub>0x00 - Not defeated<br>0x01 - Defeated</sub> | +1016D09 | +101910D | +101B511 | +101D915 | +101FD19 | +102211D | +1024521 | +1026925 |
| Turn Active<br><sub>0x00 - No<br>0x01 - Yes</sub> | +1016D1C | +1019120 | +101B524 | +101D928 | +101FD2C | +1022130 | +1024534 | +1026938 |
| Max HP | +1016D68 | +101916C | +101B570 | +101D974 | +101FD78 | +102217C | +1024580 | +1026984 |
| Current HP | +1016D6C | +1019170 | +101B574 | +101D978 | +101FD7C | +1022180 | +1024584 | +1026988 |
| Max EP | +1016D70 | +1019174 | +101B578 | +101D97C | +101FD80 | +1022184 | +1024588 | +102698C |
| Current EP | +1016D72 | +1019176 | +101B57A | +101D97E | +101FD82 | +1022186 | +102458A | +102698E |
| Current CP | +1016D74 | +1019178 | +101B57C | +101D980 | +101FD84 | +1022188 | +102458C | +1026990 |
| Current EXP | +1016D78 | +101917C | +101B580 | +101D984 | +101FD88 | +102218C | +1024590 | +1026994 |
| Status Effect<br><sub>bit0 - Poison<br>bit1 - Frozen<br>bit2 - Petrified<br>bit3 - Sleep<br>bit4 - Mute<br>bit5 - Blind<br>bit6 - Seal<br>bit7 - Confuse</sub>| +1016D98 | +101919C | +101B5A0 | +101D9A4 | +101FDA8 | +10221AC | +10245B0 | +10269B4 |
| Status Effect<br><sub>bit0 - Faint<br>bit1 - Deathblow<br>bit2 - DEF down<br>bit3 - Rage<br>bit4 - Art Guard<br>bit5 - Craft Guard<br>bit6 - MOV up<br>bit7 - MOV down</sub>| +1016D99 | +101919D | +101B5A1 | +101D9A5 | +101FDA9 | +10221AD | +10245B1 | +10269B5 |
| Status Effect<br><sub>bit0 - STR Up<br>bit1 - STR Down<br>bit2 - DEF Up<br>bit3 - DEF up<br>bit4 - SPD up<br>bit5 - SPD down<br>bit6 - ADF up<br>bit7 - ADF down</sub>| +1016D9A | +101919E | +101B5A2 | +101D9A6 | +101FDAA | +10221AE | +10245B2 | +10269B6 |
| Status Effect<br><sub>bit0 - AGL up<br>bit1 - AGL down<br>bit2 - Immunity<br>bit3 - Suspension<br>bit4 - Morph<br>bit7 - K.O.</sub>| +1016D9B | +101919F | +101B5A3 | +101D9A7 | +101FDAB | +10221AF | +10245B3 | +10269B7 |