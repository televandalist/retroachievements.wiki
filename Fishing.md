[Fishing Locations](#fishing-locations)<br>
[Bait Bitflags](#bait-bitflags)<br>

### Fishing Locations
For some reason, Map IDs related to fishing have separate values that are used in the Bracer Notebook. These are the "Location IDs" listed here:
| Map ID      | Location ID | Location     |
| :---        |    :----:   |          ---: |
| 0x015f | 0x01 | Milch Road Pool |
| 0x0160 | 0x02 | Verte Bridge |
| 0x0161 | 0x03 | Mistwald Clear Stream |
| 0x0162 | 0x04 | Rolent Sewers |
| 0x0163 | 0x05 | Bright Family Pond |
| 0x0164 | 0x06 | Elize Highway River |
| 0x0168 | 0x0a | Ravennue Village Pond |
| 0x0169 | 0x0b | West Bose Highway Pond |
| 0x016a | 0x0c, 0x0d | Lakeshore Inn |
| 0x0172 | 0x14 | Varenne Lighthouse Cliff |
| 0x0173 | 0x15 | Manoria Village |
| 0x0174 | 0x16 | Gull Seaside Way Shoals |
| 0x0175 | 0x17 | Gull Seaside Way Beach |
| 0x0176 | 0x18 | Ruan, Roubine River South |
| 0x0177 | 0x19 | Ruan, Roubine River North |
| 0x0178 | 0x1a | Air-Letten Waterfall |
| 0x0179 | 0x1b | Air-Letten Waterfall |
| 0x017a | 0x1c | Sapphirl Tower (1F) |
| 0x017b | 0x1d | Sapphirl Tower (5F) |
| 0x017c | 0x1e | Kaldia Tunnel River |
| 0x017d | 0x1f | Kaldia Underground Lake |
| 0x017e | 0x20 | Underground Lake Depths |
| 0x017f | 0x21 | Elmo Outskirts Pool |
| 0x0180 | 0x22 | Maple Leaf Inn Garden Pond |
| 0x0181 | 0x23 | Tratt Plains Road Pool |
| 0x0182 | 0x24 | Leiston Fortress Moat |
| 0x0186 | 0x28 | Scenic Route, Romal Pond |
| 0x0187 | 0x29 | Grancel Sewers (East) |
| 0x0188 | 0x2b | Grancel Sewers (West) |
| 0x0189 | 0x2a | Grancel Sewers (North) |
| 0x018a | 0x2c | Grancel Port (Rear) |
| 0x018b | 0x2d | Grancel Castle Entrance |
| 0x018c | 0x2e | Grancel Queen's Terrace |
| 0x018d | 0x2f | Erbe Royal Villa Canal |


### Bait Bitflags
In the fishing guide, each fish has a section that lists which type of bait was used to catch it. These are determined by bit flags spanning five 8-bit addresses. Keep in mind that most of these aren't even possible, but I'm listing them anyway.

| Address      | Bit Flag and Bait
| :---        |    :----   |
| • 0xc62b48 (Rockeater)<br>• 0xc62bc6 (Yamany)<br>• 0xc62c44 (Rainbow Trout)<br>• 0xc62cc2 (Tiger Rockfish)<br>• 0xc62d40 (Pearlglass)<br>• 0xc62dbe (Dace)<br>• 0xc62e3c (Trout)<br>• 0xc62eba (Valleria Bass)<br>• 0xc62f38 (Snakehead)<br>• 0xc62fb6 (Garvelze)<br>• 0xc63034 (Liberl Carp)<br>• 0xc630b2 (Eel)<br>• 0xc63130 (Carp)<br>• 0xc631ae (Salmon)<br>• 0xc6322c (Granakor)<br>• 0xc632aa (Golden Angelfish)<br>• 0xc63328 (Octopus)<br>• 0xc633a6 (Mahi-mahi)<br>• 0xc63424 (Sea Bass)<br>• 0xc634a2 (Blue Marlin)<br>• 0xc63520 (Kasago)<br>• 0xc6359e (Great Blackfish)<br>• 0xc6361c (Crab)<br>• 0xc6369a (Claudine)<br>• 0xc63718 (Gigangora)<br>• 0xc63796 (Dynatrad) | • bit0 - Rockeater<br>• bit1 - Yamany<br>• bit2 - Rainbow Trout<br>• bit3 - Tiger Rockfish<br>• bit4 - Pearlglass<br>• bit5 - Dace<br>• bit6 - Trout<br>• bit7 - Valleria Bass |
| • 0xc62b49 (Rockeater)<br>• 0xc62bc7 (Yamany)<br>• 0xc62c45 (Rainbow Trout)<br>• 0xc62cc3 (Tiger Rockfish)<br>• 0xc62d41 (Pearlglass)<br>• 0xc62dbf (Dace)<br>• 0xc62e3d (Trout)<br>• 0xc62ebb (Valleria Bass)<br>• 0xc62f39 (Snakehead)<br>• 0xc62fb7 (Garvelze)<br>• 0xc63035 (Liberl Carp)<br>• 0xc630b3 (Eel)<br>• 0xc63131 (Carp)<br>• 0xc631af (Salmon)<br>• 0xc6322d (Granakor)<br>• 0xc632ab (Golden Angelfish)<br>• 0xc63329 (Octopus)<br>• 0xc633a7 (Mahi-mahi)<br>• 0xc63425 (Sea Bass)<br>• 0xc634a3 (Blue Marlin)<br>• 0xc63521 (Kasago)<br>• 0xc6359f (Great Blackfish)<br>• 0xc6361d (Crab)<br>• 0xc6369b (Claudine)<br>• 0xc63719 (Gigangora)<br>• 0xc63797 (Dynatrad) | • bit0 - Snakehead<br>• bit1 - Garvelze<br>• bit2 - Liberl Carp<br>• bit3 - Eel<br>• bit4 - Carp<br>• bit5 - Salmon<br>• bit6 - Granakor<br>• bit7 - Gold Angelfish |
| • 0xc62b4a (Rockeater)<br>• 0xc62bc8 (Yamany)<br>• 0xc62c46 (Rainbow Trout)<br>• 0xc62cc4 (Tiger Rockfish)<br>• 0xc62d42 (Pearlglass)<br>• 0xc62dc0 (Dace)<br>• 0xc62e3e (Trout)<br>• 0xc62ebc (Valleria Bass)<br>• 0xc62f3a (Snakehead)<br>• 0xc62fb8 (Garvelze)<br>• 0xc63036 (Liberl Carp)<br>• 0xc630b4 (Eel)<br>• 0xc63132 (Carp)<br>• 0xc631b0 (Salmon)<br>• 0xc6322e (Granakor)<br>• 0xc632ac (Golden Angelfish)<br>• 0xc6332a (Octopus)<br>• 0xc633a8 (Mahi-mahi)<br>• 0xc63426 (Sea Bass)<br>• 0xc634a4 (Blue Marlin)<br>• 0xc63522 (Kasago)<br>• 0xc635a0 (Great Blackfish)<br>• 0xc6361e (Crab)<br>• 0xc6369c (Claudine)<br>• 0xc6371a (Gigangora)<br>• 0xc63798 (Dynatrad) | • bit0 - Octopus<br>• bit1 - Mahi-mahi<br>• bit2 - Sea Bass<br>• bit3 - Blue Marlin<br>• bit4 - Kasago<br>• bit5 - Great Blackfish<br>• bit6 - Crab<br>• bit7 - Claudine |
| • 0xc62b4b (Rockeater)<br>• 0xc62bc9 (Yamany)<br>• 0xc62c47 (Rainbow Trout)<br>• 0xc62cc5 (Tiger Rockfish)<br>• 0xc62d43 (Pearlglass)<br>• 0xc62dc1 (Dace)<br>• 0xc62e3f (Trout)<br>• 0xc62ebd (Valleria Bass)<br>• 0xc62f3b (Snakehead)<br>• 0xc62fb9 (Garvelze)<br>• 0xc63037 (Liberl Carp)<br>• 0xc630b5 (Eel)<br>• 0xc63133 (Carp)<br>• 0xc631b1 (Salmon)<br>• 0xc6322f (Granakor)<br>• 0xc632ad (Golden Angelfish)<br>• 0xc6332b (Octopus)<br>• 0xc633a9 (Mahi-mahi)<br>• 0xc63427 (Sea Bass)<br>• 0xc634a5 (Blue Marlin)<br>• 0xc63523 (Kasago)<br>• 0xc635a1 (Great Blackfish)<br>• 0xc6361f (Crab)<br>• 0xc6369d (Claudine)<br>• 0xc6371b (Gigangora)<br>• 0xc63799 (Dynatrad) | • bit0 - Gigangora<br>• bit1 - Dynatrad<br>• bit6 - Earthworm<br>• bit7 - River Bug |
| • 0xc62b4c (Rockeater)<br>• 0xc62bca (Yamany)<br>• 0xc62c48 (Rainbow Trout)<br>• 0xc62cc6 (Tiger Rockfish)<br>• 0xc62d44 (Pearlglass)<br>• 0xc62dc2 (Dace)<br>• 0xc62e40 (Trout)<br>• 0xc62ebe (Valleria Bass)<br>• 0xc62f3c (Snakehead)<br>• 0xc62fba (Garvelze)<br>• 0xc63038 (Liberl Carp)<br>• 0xc630b6 (Eel)<br>• 0xc63134 (Carp)<br>• 0xc631b2 (Salmon)<br>• 0xc63230 (Granakor)<br>• 0xc632ae (Golden Angelfish)<br>• 0xc6332c (Octopus)<br>• 0xc633aa (Mahi-mahi)<br>• 0xc63428 (Sea Bass)<br>• 0xc634a6 (Blue Marlin)<br>• 0xc63524 (Kasago)<br>• 0xc635a2 (Great Blackfish)<br>• 0xc63620 (Crab)<br>• 0xc6369e (Claudine)<br>• 0xc6371c (Gigangora)<br>• 0xc6379a (Dynatrad) | • bit0 - Dumplings<br>• bit1 - Roe<br>• bit2 - River Snail<br>• bit3 - Frog<br>• bit4 - Red Flies<br>• bit5 - Polychaete<br>• bit6 - Shrimplet |

 
