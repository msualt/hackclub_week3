# hackclub_week3
Stylophone redesigned for Hackclub Week 3
<img width="1127" height="620" alt="Screenshot 2026-10-23 231119" src="https://github.com/user-attachments/assets/adfbe2ed-253f-400e-9020-8d58d69e8988" />
This is the render for my Stylophone. I've always thought they were cool, but also if you wanted to play it with your friends you were stuck to one instrument. I also noticed that they were just really bulky and large, as well as inconvenient to really carry. I designed this to be as thin and small as possible, and maybe to be able to carry it on a keychain if you really waned.
<img width="1073" height="502" alt="Screenshot 2026-10-23 231234" src="https://github.com/user-attachments/assets/8b065d86-3e27-4453-b051-e8a2d2d7ddc9" />
2d PCB
<img width="1274" height="633" alt="Screenshot 2026-10-23 231337" src="https://github.com/user-attachments/assets/b5911414-4cc4-4422-9bf5-a6594411005b" />
Schematic

Functionality:

First, the power goes through a USB-C port, no data. Through a series of resistors and capacitors it reaches the Arduino chip (which will be flashed by the test pins at the bottom). As there are ~20 keys on the stylophone, those keys go to a multiplexer (I tried charlie plexing but I want to be able to bridge notes (play 2 notes at the same time)). Through a stylus (not rendered), upon contact will bridge the keys to ground and be detectable by the arduino. The volume is replicated by a potentiometer, speaker is a speaker (connects to the arduino chip through a DAC), and has 6 other buttons. These buttons are tactile (4 change instruments, 2 change octave). 

I'll flash the software onto the board using a rig of pogo pins and a spare arduino.

BOM


| Item | Qty | Supplier | Cost/item | Total Cost | link |
| --- | --- | --- | --- | --- | --- |
| Double Rotary Gear Potentiometer | 1 | SHENZHEN YUXIN ELECTRONIC TECHNOLOGY CO.,  LTD | $1.90 | $1.90 | https://www.aliexpress.us/item/3256808822041313.html?spm=a2g0o.cart.0.0.e67638da9SmSW7&mp=1&pdp_npi=6%40dis%21USD%21USD+1.90%21USD+1.90%21%21USD+1.90%21%21%21%402101ca8b17928095349731680e0d69%2112000047561194191%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| Hc-49s | 1 | Shenzhen Baishun Microelectronics Co., Ltd. | $1.38 | $1.38 | https://www.aliexpress.us/item/3256806035288739.html?spm=a2g0o.cart.0.0.e67638da9SmSW7&mp=1&pdp_npi=6%40dis%21USD%21USD+1.38%21USD+1.38%21%21USD+1.38%21%21%21%402101ca8b17928095349731680e0d69%2112000036342851380%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| Mini Speaker | 1 | Eiechip | $3.85 | $3.85 | https://www.aliexpress.us/item/3256809614662750.html?spm=a2g0o.cart.0.0.e67638da0BVdCW&mp=1&pdp_npi=6%40dis%21USD%21USD+7.71%21USD+3.85%21%21USD+3.85%21%21%21%40210328c017928097057944617e1079%2112000050209670104%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| 0603 Capacitors | 1 | PUMUDSY | $3.49 | $3.49 | https://www.aliexpress.us/item/3256806000573490.html?spm=a2g0o.cart.similar_items.1.668738daH8WoMT&utparam-url=scene%3Aimage_search%7Cquery_from%3Acart_soldout_item%7Cx_object_id%3A1005006186888242%7C_p_origin_prod%3A&algo_pvid=c5d6998d-fbac-40a5-a8e3-fab212a72010&algo_exp_id=c5d6998d-fbac-40a5-a8e3-fab212a72010&pdp_ext_f=%7B%22order%22%3A%223218%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.34%212.89%21%21%2128.79%2119.16%21%402101c28d17964329379588214e111c%2112000036220573165%21sea%21US%212965475174%21X%211%210%21n_tag%3A-29911%3Bd%3Ad23a826f%3Bm03_new_user%3A-29895&gatewayAdapt=4itemAdapt |
| UCM0J221MCL1GS | 4 | Nichicon | $0.56 | $2.24 | https://www.digikey.com/en/products/detail/nichicon/UCM0J221MCL1GS/4991824 |
| MCP23017-E/SO | 4 | Microchip Technology | $1.62 | $6.48 | https://www.digikey.com/en/products/detail/microchip-technology/MCP23017-E-SO/894271https://www.digikey.com/en/products/detail/microchip-technology/MCP23017-E-SO/894271 |
| ATMEGA32U4-AU | 4 | Microchip Technology | $5.29 | $21.16 | https://www.digikey.com/en/products/detail/microchip-technology/ATMEGA32U4-AU/1914602 |
| LM386N-1 | 1 | Shenzhen crador Technology Co., Ltd. | $1.60 | $1.60 | https://www.aliexpress.us/item/3256806565410890.html?spm=a2g0o.cart.0.0.633638daoFHugw&mp=1&pdp_npi=6%40dis%21USD%21USD+1.60%21USD+0.99%21%21USD+0.99%21%21%21%402101e5ab17928103719767913e0ded%2112000038184697503%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| PCB | 1 | JLCPCB | $3.30 | $3.30 | https://jlcpcb.com |
| Multimeter Probe | 1 | XINGWEIQIANG-09 | $0.99 | $0.99 | https://www.aliexpress.us/item/3256805754330375.html?spm=a2g0o.cart.0.0.730538dafzkk7q&mp=1&pdp_npi=6%40dis%21USD%21USD+1.78%21USD+1.78%21%21USD+1.78%21%21%21%40210328df17928110851318123e0f2b%2112000034961777940%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| Multimeter Probe | 1 | ThinkingLeader | $0.99 | $0.99 | https://www.aliexpress.us/item/2251832802518998.html?spm=a2g0o.cart.0.0.730538dafzkk7q&mp=1&pdp_npi=6%40dis%21USD%21USD+1.32%21USD+1.32%21%21USD+1.32%21%21%21%40210328df17928110851318123e0f2b%2166819747268%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| 1x6 Pogo Pins | 1 | RTLECS Precision | $3.83 | $3.83 | https://www.aliexpress.us/item/3256804960956555.html?spm=a2g0o.cart.0.0.5de638daQSWFBy&mp=1&pdp_npi=6%40dis%21USD%21USD+3.83%21USD+3.83%21%21USD+3.32%21%21%21%402101e81117928119416688503e0e01%2112000041502007192%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| USB4215-03-A | 2 | GCT | $0.53 | $1.06 | https://www.digikey.com/en/products/detail/gct/USB4215-03-A/24395489 |
| 603 resistors | 1 | FXI Electronics Co. Ltd | $4.85 | $4.85 | https://www.aliexpress.us/item/3256810592729327.html?spm=a2g0o.cart.0.0.668738daH8WoMT&mp=1&pdp_npi=6%40dis%21USD%21USD+12.13%21USD+4.85%21%21USD+4.85%21%21%21%402101c28d17964328500055168e111c%2112000053479657508%21ct%21US%212965475174%21%211%210%21&gatewayAdapt=glo2usa |
| Estimated total shipping | 1 |  |  | $9.54 |  |
| Total | 1 |  |  | $66.66 |  |
