This project is an end-to-end encrypted Tactical 2G GSM Base Station running on Ubuntu 22.04, utilizing USRP B210 hardware within a local network environment.

The primary objective is to establish an isolated (or controlled) communication network independent of commercial operators, capable of managing its own SIM cards and mobile devices.

Below is the technical summary and architecture of the project:
1. Hardware & Frequency Architecture

    Radio Hardware: USRP B210 (running with UHD Driver).

    Operating Frequency: DCS 1800 MHz (Selected for a cleaner spectrum and tactical usage).

    Channel Structure: Single TRX (Single Antenna/Channel), ARFCN 700.

    Network Identity: MCC: 724 / MNC: 65 (Name: BAZ_A or TaktikBaz).

2. Software Architecture (Stack Hierarchy)

The system operates in a bottom-up chain:

    Hardware Layer (osmo-trx-uhd): The driver that communicates with the USRP B210. It transmits signals into the air and receives them.

    Base Station (osmo-bts-trx): The logical station that converts radio signals into GSM frames.

    Base Station Controller (osmo-bsc): The unit that manages frequencies, channels (Timeslots), and determines which antenna phones connect to.

    Signal Router (osmo-stp): The backbone carrying SS7 signals within the GSM world. It connects the MSC and BSC.

    Mobile Switching Center (osmo-msc): The brain of the system. It recognizes subscribers, establishes calls, and manages SMS.

    SIP Connector (osmo-sip-connector): Translates GSM signals (MNCC) into the language of internet telephony (SIP).

    PBX (Asterisk): The private branch exchange managing call rules. Call recording, routing, and IVR run here.

    Operator Terminal (baresip): The command center on your PC. A terminal-based softphone used to answer and initiate calls.

3. Critical Configuration Adjustments

Several obstacles were overcome during the project through specific configurations:

    USRP Argument Resolution: Fixed the dev-args quotation and multi-device error in osmo-trx-uhd. The device was successfully introduced to the system using the type=b200,serial=... format.

    Audio Issue (PulseAudio): To ensure audio functionality in a "headless" (terminal-only) environment, PulseAudio was forced into autospawn=yes and exit-idle-time=-1 mode to remain permanently active. It was then integrated with Baresip.

    Call Security (Call Screening): A special macro was added to extensions.conf in Asterisk. Even if you answer a call, audio is not transmitted to the other party until you press the '1' key (Tactical security measure).

4. Operational Scripts

Two Bash scripts were created to manage the system with a single command:

    ./baslat.sh (Start): Starts all services in the correct order (STP -> MSC -> TRX -> BTS -> BSC) with necessary delays and error checks.

    ./durdur.sh (Stop): Safely terminates services to ensure the USRP hardware does not remain locked, preventing "Device busy" errors upon restart.

5. Conclusion

Currently, you have a GSM Operator that is:

    Broadcasting its own GSM signal,

    Accessible by mobile phones,

    Capable of recording calls,

    Managed via a computer terminal (Baresip),

    Active and Fully Operational.



    Elbette, hazırladığımız `README.md` dosyasını, formatını ve kod bloklarını birebir koruyarak, içindeki açıklamaları ve kod yorumlarını teknik bir İngilizceye çevirdim.

Bunu direkt kopyalayıp kullanabilirsin:

```markdown
# 📡 MOBCSEC - Active GSM Operations Guide (Phase 1)

This project contains the fundamental building blocks of the **MOBCSEC Tactical Field Communication System**. This documentation covers the hierarchical management of **Osmocom** services, **Asterisk** integration, and end-unit (**Baresip**) configurations.

**Objective:** To establish a private GSM network, manage internal/external calls, and record all communications.

---

## 🚀 1. Strategic Startup Sequence (Osmocom Stack)

Osmocom services are chained together. An incorrect sequence will cause the system to fall into a "No Service" error.

⚠️ **Rule:** Do not start a service until the previous service is in the **"Running"** state.

1.  `osmo-mgw` (Media Gateway)
2.  `osmo-hlr` (Subscriber Database)
3.  `osmo-ggsn` (Internet Gateway)
4.  `osmo-sgsn` (Data Management)
5.  `osmo-msc` (Mobile Switching Center)
6.  `osmo-bsc` (Base Station Controller)
7.  `osmo-trx-lms` (Hardware/LimeSDR Driver)
8.  `osmo-bts-trx` (Radio Transceiver)
9.  `osmo-pcu` (Packet Control Unit)
10. `osmo-cbc` (Cell Broadcast Center)

---

## 🛠️ 2. Installation (Asterisk & SIP Connector)

To overcome Asterisk package issues on Debian Trixie/Testing versions, the `Sid` repository is used temporarily.

### Installation Steps

```bash
# 1. Temporarily add the Sid (Unstable) repository
echo "deb [http://deb.debian.org/debian/](http://deb.debian.org/debian/) sid main" | sudo tee /etc/apt/sources.list.d/sid.list

# 2. Update the list
sudo apt-get update

# 3. Install Packages
sudo apt-get install -y osmo-sip-connector asterisk pulseaudio

# 4. CLEANUP (Mandatory for system stability)
sudo rm /etc/apt/sources.list.d/sid.list
sudo apt-get update

```

**Check:**

```bash
sudo systemctl status asterisk
# You should see "Active: active (running)".

```

---

## 🔗 3. Bridge Setup: MNCC & SIP Integration

To connect the GSM network to the VoIP world, `osmo-sip-connector` and `osmo-msc` must be configured.

### A. SIP Connector Configuration (`/etc/osmocom/osmo-sip-connector.cfg`)

Clear the file content and add the following:

```ini
log stderr
 logging filter all 1
 logging color 1
 logging print category 1
 logging timestamp 1
 logging level all debug
!
line vty
 no login
!
app
 sip
  remote 127.0.0.1 5060
  local 127.0.0.1 5062
 mncc
  socket-path /tmp/msc_mncc

```

### B. MSC Configuration (`/etc/osmocom/osmo-msc.cfg`)

You must specify to the MSC that it will use SIP.

```ini
network
 network country code 724
 mobile network code 64
 short name Miralium
 long name Miralium Research
 authentication optional
 encryption a5 0
 mm info 1
 mgw 0
  remote-ip 127.0.0.1
  remote-port 2427
  local-port 2728

msc
 assign-tmsi
 ! --- MNCC SOCKET SETTING ---
 mncc external /tmp/msc_mncc
 ! ---------------------------

log stderr
 logging filter all 1
 logging print extended-timestamp 1
 logging print category 1
 logging print category-hex 0
 logging print level 1
 logging print file basename last

```

### C. Connecting Services (Restart Order)

This order is essential for the socket to be created correctly:

```bash
# 1. First MSC (Creates the socket)
systemctl restart osmo-msc

# 2. Wait
sleep 2

# 3. Then Connector (Connects to the socket)
systemctl restart osmo-sip-connector

# Log Check:
journalctl -u osmo-sip-connector -f
# You must see "MNCC socket connected!".

```

---

## 🧠 4. Asterisk Configuration (The Brain)

### A. SIP Definitions (`/etc/asterisk/sip.conf`)

```ini
[general]
udpbindaddr=0.0.0.0:5060
context=public
allowguest=yes      ; For flexibility in tactical networks
srvlookup=yes

; --- OSMOCOM CONNECTION ---
[osmocom]
type=friend
host=127.0.0.1      ; Where is Osmocom? (On the same machine)
port=5062           ; Osmo-SIP-Connector port
context=gsm-gelen   ; Incoming calls go to this rule
insecure=port,invite
disallow=all        ; Disallow everything first
allow=alaw          ; Open GSM compatible codecs
allow=ulaw
allow=gsm
dtmfmode=rfc2833

```

### B. PJSIP Configuration (`/etc/asterisk/pjsip.conf`)

Modern SIP stack settings and Terminal Agent (Baresip) authorization.

```ini
[global]
type=global
user_agent=Mobsec_Tactical

[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

; --- GSM NETWORK ---
[osmocom]
type=identify
endpoint=osmocom-endpoint
match=127.0.0.1

[osmocom-endpoint]
type=endpoint
context=gsm-gelen
disallow=all
allow=alaw,ulaw,gsm
direct_media=no

; --- COMMAND CENTER (BARESIP - 1001) ---
[1001]
type=endpoint
context=gsm-gelen
disallow=all
allow=alaw,ulaw,gsm
auth=auth1001
aors=1001
direct_media=no

[auth1001]
type=auth
auth_type=userpass
password=1234
username=1001

[1001]
type=aor
max_contacts=1

```

### C. Call Rules & Dialplan (`/etc/asterisk/extensions.conf`)

The heart of the system. Emergency, recording, and routing rules.

```ini
[general]
static=yes
writeprotect=no

[gsm-gelen]
; ============================================================================
; 🛡️ TACTICAL FIELD COMMUNICATION SYSTEM - COMMAND CODES
; ============================================================================

; --- 🚨 EMERGENCY / MASS ANNOUNCEMENT (Code: 777) ---
exten => 777,1,NoOp(!!! STARTING EMERGENCY SIREN AND ANNOUNCEMENT !!!)
exten => 777,n,Playback(beep)
; You can add phones in your network to the line below using '&'
exten => 777,n,Page(PJSIP/osmocom-endpoint/sip:29160422@127.0.0.1:5062,d)
exten => 777,n,Hangup()

; --- 🧪 ECHO TEST (Code: 999) ---
exten => 999,1,Answer()
exten => 999,n,Echo()
exten => 999,n,Hangup()

; ----------------------------------------------------------------------------
; INTERNAL COMMUNICATION (GSM NETWORK) & AUTO RECORDING
; ----------------------------------------------------------------------------
exten => _XXXXXXXX,1,NoOp(--- INTERNAL CALL: ${EXTEN} ---)
; Filename: YYYYMMDD-HHMMSS_Caller_Callee.wav
exten => _XXXXXXXX,n,Set(FILENAME=/var/spool/asterisk/monitor/${STRFTIME(${EPOCH},,%Y%m%d-%H%M%S)}_${CALLERID(num)}_to_${EXTEN}.wav)
exten => _XXXXXXXX,n,MixMonitor(${FILENAME},,chmod 777 ${FILENAME})
exten => _XXXXXXXX,n,Dial(PJSIP/osmocom-endpoint/sip:${EXTEN}@127.0.0.1:5062,60)
exten => _XXXXXXXX,n,Hangup()

; ----------------------------------------------------------------------------
; EXTERNAL WORLD SIMULATION (Calls starting with 0 and +90)
; ----------------------------------------------------------------------------
; Redirects to the terminal in the command center (1001).

; [Starts with 0]
exten => _0.,1,NoOp(--- EXTERNAL CALL ---)
exten => _0.,n,Ringing()
exten => _0.,n,Set(CALLERID(name)=CALLEE->${EXTEN})
exten => _0.,n,Set(FILENAME=/var/spool/asterisk/monitor/${STRFTIME(${EPOCH},,%Y%m%d-%H%M%S)}_EXTERNAL_${CALLERID(num)}_to_${EXTEN}.wav)
exten => _0.,n,MixMonitor(${FILENAME},,chmod 777 ${FILENAME})
exten => _0.,n,Dial(PJSIP/1001,120)
exten => _0.,n,Hangup()

; [Starts with +90]
exten => _+90XXXXXXXXXX,1,NoOp(--- EXTERNAL CALL +90 ---)
exten => _+90XXXXXXXXXX,n,Ringing()
exten => _+90XXXXXXXXXX,n,Set(CALLERID(name)=CALLEE->${EXTEN})
exten => _+90XXXXXXXXXX,n,Set(FILENAME=/var/spool/asterisk/monitor/${STRFTIME(${EPOCH},,%Y%m%d-%H%M%S)}_EXTERNAL_${CALLERID(num)}_to_${EXTEN}.wav)
exten => _+90XXXXXXXXXX,n,MixMonitor(${FILENAME},,chmod 777 ${FILENAME})
exten => _+90XXXXXXXXXX,n,Dial(PJSIP/1001,120)
exten => _+90XXXXXXXXXX,n,Hangup()

```

---

## 💻 5. Terminal Client (Baresip)

The terminal-based SIP client used to join the system from the command center.

### Installation and Settings

1. **Download:** `sudo apt install baresip`
2. **First Run:** Type `baresip`, wait for folders to be created, and exit with `q`.
3. **Account Definition (`~/.baresip/accounts`):**
```
<sip:1001@127.0.0.1>;auth_pass=1234;auth_user=1001;regint=60

```


4. **Audio Settings (`~/.baresip/config`):**
* Remove the `#` at the beginning of `module_load pulse.so`.
* Add a `#` to the beginning of `module_load alsa.so`.
* Set `audio_player`, `audio_source`, `audio_alert` values to `pulse`.



⚠️ **IMPORTANT:** Baresip should **not** be run as root! Run it with a normal user (mobsec).

---

## 🔎 6. Verification and Records

**Port Check:**

```bash
sudo ss -tulpn | grep asterisk
# If you see the line 0.0.0.0:5060, the process is complete.

```

**Accessing Voice Records:**
All calls are recorded automatically.

```bash
cd /var/spool/asterisk/monitor/
ls -l

```

**Enter Asterisk Console:**

```bash
sudo asterisk -rvvv

```

```

```
