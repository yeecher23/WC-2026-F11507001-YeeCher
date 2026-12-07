# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

<img width="2560" height="1518" alt="image" src="https://github.com/user-attachments/assets/2d834d48-cac6-4590-90f7-d2c00ed02701" />

Record the values from your log:

```text
Satellite orbit height = 600 km
Configured propagation delay = 20 ms
Observed downlink delay = 18.885 ms
Observed DL Doppler shift = 57.34 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?
- Propagation delay is the time taken for the signal to travel and is a configured value at 20ms while the first downlink delay is the travel time of the signal from satellite to UE. It may not be the same because propagation delay is a configured value while the first downlink delay depends on the simulated satellite's position and changes as it moves
2. Which line proves that the UE successfully found and synchronized with the cell?
- Initial sync successful, PCI=0

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 1
MIB transport channel = BCH (0)
SIB1 frame number = 2
SIB1 transport channel = DL-SCH (4)
SIB1 trackingAreaCode = 00a000
```

<img width="2560" height="1508" alt="image" src="https://github.com/user-attachments/assets/177576a0-0b32-4b06-bee9-493694a55abe" />

<img width="2560" height="1498" alt="image" src="https://github.com/user-attachments/assets/b46780fc-05d4-490e-9256-8ac968677782" />

Briefly answer below the screenshots:

1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?
- The gNB broadcasts both messages periodically so any UE can read them when it starts listening. If the gNB only broadcasts once, the UE might miss it
2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?
- The satellite link changes how the signal travels, but the UE still needs the cell's basic access settings. The UE uses MIB to find SIB1 then reads SIB1 to learn whether it can access the cell

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = DL-SCH (4)
ntn-UlSyncValidityDuration-r17 = s5
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17
```

<img width="2560" height="1512" alt="image" src="https://github.com/user-attachments/assets/d1fc567a-bbb0-483e-ab23-aea81992ba8e" />

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```
<img width="2540" height="1496" alt="image" src="https://github.com/user-attachments/assets/5271d61c-ebe9-4b6e-b2ac-19feaf06f4f2" />

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?
- It provides the sync validity duration, timing, drift, satellite position and velocity
2. Why does an NTN UE need timing/drift and satellite position/velocity information?
- To know the satellite's position and how long the signal takes to be sent. The signal travel time and Doppler shift change. The UE uses this information to adjust when it transmits and what frequency it transmits at, so its uplink arrives at the expected time and frequency.
3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?
- Yes. It shows that the UE decoded the scheduling offset broadcast in SIB19 and used the same value

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 187
Successful-chain PRACH frame.slot = 326.4
Successful-chain preambleIndex = 37
```

<img width="2560" height="1496" alt="image" src="https://github.com/user-attachments/assets/50a4b742-1b2c-4d28-8d9a-33c184bbb6d8" />

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 65977
RAPID = 17
RACH Attempt Number = 0
```

<img width="2560" height="1510" alt="image" src="https://github.com/user-attachments/assets/756be782-b81a-4b97-bdb5-d2034713050e" />

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?
- The matching preambleIndex is 17. This shows that the gNB's random access response is for preamble 17
2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?
- No. The UE log records its PRACH transmission attempts, while the RAPID in the gNB tracer identifies the preamble the gNB responded to. The other attempts may have been sent but not detected by the gNB, or their responses may not have been captured in the trace

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 82730
RA-RNTI = 65
RAPID = 37
Timing Advance = 0
Temporary C-RNTI = 41031
```

<img width="2560" height="1508" alt="image" src="https://github.com/user-attachments/assets/2f840c9f-29c6-45d9-837b-dbc258e66323" />

Submit one screenshot with the RAR fields expanded, then briefly answer:

1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?
- Yes. It indicates that the gNB detected the preamble the UE sent and responded to it
2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?
- It gives the UE a temporary identifier during random access. It should appear in packet's MAC context

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

<img width="2560" height="1506" alt="image" src="https://github.com/user-attachments/assets/1c2fee97-b510-4c21-bf92-7fe084284095" />

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 82737
Context RNTI = 41031
ue-Identity type = randomValue
establishmentCause = mo-signalling
```

Briefly answer below the screenshot:

1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?
- Yes. It shows that the gNB can link request to that random access attempt from the UE. 
2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?
- No. UE only asked for a connection through rrcsetuprequest but gNB has not confirmed that the setup is complete.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number = 82738
Context RNTI = 41031
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

<img width="2560" height="1498" alt="image" src="https://github.com/user-attachments/assets/60a2def7-4d22-4db0-a238-f768cc7a98ba" />

Briefly answer below the screenshot:

1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?
- It is from gNB to UE. It is Msg4 of the 4 step procedure and where gNB attempts to setup the RRC connection with the UE
2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?
- The gNB completes contention resolution by confirming which UE's Msg3 it accepted. In the same downlink transmission, RRCSetup configures SRB1 for further RRC signalling and provides the UE’s radio settings in masterCellGroup

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

<img width="2560" height="1496" alt="image" src="https://github.com/user-attachments/assets/e1c90b81-da90-4e35-ad70-aa72aa00daa6" />

<img width="2560" height="1498" alt="image" src="https://github.com/user-attachments/assets/d1aec46f-1ca0-4a73-8eae-83461f37f26c" />

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = 83453
Context RNTI = 41031
rrc-TransactionIdentifier = 1
selectedPLMN-Identity = 1
```

Briefly answer below the screenshot:

1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?
2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

<img width="2560" height="1506" alt="image" src="https://github.com/user-attachments/assets/7dd27c7b-13ba-4ff0-b64a-9badc27b9faf" />

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 1820
Received NR_RRCSetup = line 1821
State = NR_RRC_CONNECTED = line 1823
Generating RRCSetupComplete = line 1825
```

Briefly answer below the screenshot:

1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?
- It only shows that random access succeeded, it does not show the UE sending RRC connection successful to the gNB
2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?
- It proves that the UE is connected to gNB and they can communicate between each other. It does not prove that 5GC registration and pdu session establishment has been complete yet

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

<img width="948" height="912" alt="image" src="https://github.com/user-attachments/assets/77d53bff-8bf2-4332-bcd4-c1b560bfcbd0" />

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| Message sequence and message names | PRACH, RAR, RRCsetuprequest, RRCsetup, RRCsetupcomplete | PRACH, RAR, RRCsetuprequest, RRCsetup, RRCsetupcomplete | Same | 	UE log lines 2099, 2105 |
| System information the UE must read | MIB, SIB1 | MIB, SIB1, SIB19 | Different | UE log line 111 (Found SIB19) |
| Timing relationship between Msg2 and Msg3 | Msg3 follows uplink grant in RAR | Msg3 still follows but with delay | Different | UE log: RAR at 327.1 (line 2105), Msg3 at 331.9 (line 2107) |
| Number of Msg1 transmissions | 1 | Multiple | Different |	UE log: 11 placing PRACH |
| Source of the timing advance | gNB sends timing advance command in Msg2 | UE computes NTN timing | Different | 	UE log: Found SIB19 and computed timing_advance | 
| Final RRC state | NR_RRC_Connected | NR_RRC_Connected | Same |	UE log line 2111; RRCSetupComplete |

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.
- The only extra step in Lab 6 is reading SIB19; the Msg1 to Msg4 sequence, RRCSetupComplete, and final RRC state are the same. The Msg2-to-Msg3 gap and the timing advance calculation differ because Lab 6 accounts for satellite delay. The extra Msg1 transmissions are retries of the same step.
2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.
- Yes. In both labs, it shows that the UE has entered the RRC connected state with the gNB, over a terrestrial link in Lab 5 and a simulated satellite link in Lab 6. In neither lab does that state alone prove registration with the 5G core, PDU session establishment.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
