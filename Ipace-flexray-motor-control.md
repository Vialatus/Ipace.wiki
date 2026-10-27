Hisory:
https://comma-ai.medium.com/hacking-an-audi-performing-a-man-in-the-middle-attack-on-flexray-2710b1d29f3f

https://openinverter.org/forum/viewtopic.php?t=1210



PARTS:
FlexRay Transciever : NCV7381

CAN transciever : TJA1043
A field-programmable gate array (FPGA)The NCV7381 is the inverter board’s FlexRay transceiver. 

It’s the physical-layer chip that turns the logic-level signals from the processor into the differential BP/BM bus signals, and back again.

 It is a single-channel FlexRay transceiver compliant with the FlexRay Electrical Physical Layer Specification Rev. 3.0.1, capable of up to 10 Mbit/s. 

It does no protocol work itself: the timing, slots and frames come from a FlexRay controller inside the main processor, and the NCV7381 only handles the electrical side. <span><span><a href="https://www.onsemi.com/products/interfaces/wired-transceivers-modems/ncv7381" 


From onsemi’s evaluation board notes:  href="https://www.aipcba.cn/datasheet/manual/ncv7381dp0r2g-cm109954866-f79117950.html" 

Pin | Name | What it does
-- | -- | --
1 | INH | Output that switches the board’s regulators on when woken
2 | EN | Mode control (with STBN)
3 | VIO | Logic supply (3.3 V or 5 V, matches the processor)
4 | TxD | Data from the controller
5 | TxEN | Transmit enable (active low)
6 | RxD | Received data to the controller
7 | BGE | Bus guardian enable
8 | STBN | Mode control (with EN)
9 | RxEN | Bus activity indicator
10 | ERRN | Error/wake flag output
11 | VBAT | 12 V supply
12 | WAKE | Local wake input
13 | GND | Ground
14 | BM | Bus minus
15 | BP | Bus plus
16 | VCC | 5 V transceiver core supply

It shares this pinout with NXP’s TJA1081, so datasheets and app notes for either chip apply.

It’s the easiest place to sniff the bus.</strong> Instead of probing the differential BP/BM pair, clip a logic analyser onto <strong>RxD (pin 6) and GND. You get a clean logic-level copy of everything on the bus, and sigrok’s FlexRay decoder can work on that directly. 

Adding TxEN (pin 5 and <strong>TxD (pin 4) shows you exactly when the inverter itself is transmitting, which identifies which static slots belong to it. 
You’ll still need an analyser that samples fast enough for 10 Mbit/s. A cheap 24 MHz clone isn’t enough; one sampling at 100 MS/s or more is.
It tells you whether the inverter is even awake. The chip only transmits in Normal mode, which needs both STBN and EN high. 

In Normal mode with BGE high, the TxEN and TxD pins drive the bus, while in standby or sleep modes the bus stays idle whatever the inputs do.

 If you power the inverter on the bench and nothing happens, measure STBN, EN and INH first. That tells you whether the processor is waiting for a wake signal (from the bus, the WAKE pin, or an ignition line on the connector) before it tries to talk.

 href="https://html.alldatasheet.com/html-pdf/825542/ONSEMI/NCV7381DP0R2G/1590/7/NCV7381DP0R2G.html" 


A lone inverter probably won’t show you much.</strong> A FlexRay network needs at least two coldstart nodes to agree on timing before normal traffic begins. On its own, the inverter is likely to sit there repeating startup attempts or stay silent. Seeing the full schedule needs captures from a running car, so check whether anyone in the openinverter thread has posted logs.</li>

If you wanted to build your own FlexRay node
<p dir="ltr">The NCV7381 or TJA1081 is only half of it. You’d also need a microcontroller with a built-in FlexRay controller, such as one of the Infineon AURIX TC3xx parts, which include the ERAY module. the timing in software. reason the replacement logic board is the more practical way to get your units running. 

href="https://documentation.infineon.com/aurixtc3xx/docs/mcu1703092761626" 

Were you looking at this chip on the inverter’s control board? If so, I can help you plan probe points for a bench capture, or think through the wake-up wiring on the connector.

The NCV7381 is the inverter board’s FlexRay transceiver. It’s the physical-layer chip that turns the logic-level signals from the processor into the differential BP/BM bus signals, and back again. It is a single-channel FlexRay transceiver compliant with the FlexRay Electrical Physical Layer Specification Rev. 3.0.1, capable of up to 10 Mbit/s. It does no protocol work itself: the timing, slots and frames come from a FlexRay controller inside the main processor, and the NCV7381 only handles the electrical side. 
[onsemi](https://www.onsemi.com/products/interfaces/wired-transceivers-modems/ncv7381)

Pinout (16-pin SSOP)

From onsemi’s evaluation board notes: 
[aipcba](https://www.aipcba.cn/datasheet/manual/ncv7381dp0r2g-cm109954866-f79117950.html)

Pin	Name	What it does
1	INH	Output that switches the board’s regulators on when woken
2	EN	Mode control (with STBN)
3	VIO	Logic supply (3.3 V or 5 V, matches the processor)
4	TxD	Data from the controller
5	TxEN	Transmit enable (active low)
6	RxD	Received data to the controller
7	BGE	Bus guardian enable
8	STBN	Mode control (with EN)
9	RxEN	Bus activity indicator
10	ERRN	Error/wake flag output
11	VBAT	12 V supply
12	WAKE	Local wake input
13	GND	Ground
14	BM	Bus minus
15	BP	Bus plus
16	VCC	5 V transceiver core supply

It shares this pinout with NXP’s TJA1081, so datasheets and app notes for either chip apply.

Why this chip is useful to you

It’s the easiest place to sniff the bus. Instead of probing the differential BP/BM pair, clip a logic analyser onto RxD (pin 6) and GND. You get a clean logic-level copy of everything on the bus, and sigrok’s FlexRay decoder can work on that directly. Adding TxEN (pin 5) and TxD (pin 4) shows you exactly when the inverter itself is transmitting, which identifies which static slots belong to it. You’ll still need an analyser that samples fast enough for 10 Mbit/s. A cheap 24 MHz clone isn’t enough; one sampling at 100 MS/s or more is.
It tells you whether the inverter is even awake. The chip only transmits in Normal mode, which needs both STBN and EN high. In Normal mode with BGE high, the TxEN and TxD pins drive the bus, while in standby or sleep modes the bus stays idle whatever the inputs do. If you power the inverter on the bench and nothing happens, measure STBN, EN and INH first. That tells you whether the processor is waiting for a wake signal (from the bus, the WAKE pin, or an ignition line on the connector) before it tries to talk. 
[alldatasheet](https://html.alldatasheet.com/html-pdf/825542/ONSEMI/NCV7381DP0R2G/1590/7/NCV7381DP0R2G.html)
A lone inverter probably won’t show you much. A FlexRay network needs at least two coldstart nodes to agree on timing before normal traffic begins. On its own, the inverter is likely to sit there repeating startup attempts or stay silent. Seeing the full schedule needs captures from a running car, so check whether anyone in the openinverter thread has posted logs.

If you wanted to build your own FlexRay node

The NCV7381 or TJA1081 is only half of it. You’d also need a microcontroller with a built-in FlexRay controller, such as one of the Infineon AURIX TC3xx parts, which include the ERAY module. A Raspberry Pi can’t do this job: it has no FlexRay controller and can’t meet the timing in software. This is the expensive, difficult path, and it’s the reason the replacement logic board is the more practical way to get your units running. 
[infineon](https://documentation.infineon.com/aurixtc3xx/docs/mcu1703092761626)

Were you looking at this chip on the inverter’s control board? If so, I can help you plan probe points for a bench capture, or think through the wake-up wiring on the connector.