# M1 MacBook Recovery Procedure

By Aaileen Sarwar Syed

## Purpose

Recover an M1 MacBook to a clean, known state: erased, with the most
recent macOS version supported by the recovery tools installed
(currently macOS 26.6.2). Machines that fail any check are labelled,
recorded, and removed from the recovery queue.

## Prerequisites

- Recovery station with the recovery application installed
- Numbered recovery cable
- Charger
- Red tape and marker, for fail labelling
- Apple Configurator or a Thunderbolt hub viewer application, for port
  verification

## Procedure

### 1. Inspect the battery

Check whether the battery is swollen.

- **Swollen:** fail the machine manually in the system. Place red tape
  across the charging port so the machine is not recharged. Stop here.

### 2. Charge and verify power

Charge the laptop to approximately 20 percent.

- **Battery does not hold charge:** label as a battery fail. Stop here.
- **Port does not charge, or is visibly damaged:** verify before
  failing. Connect the machine and check whether it is readable
  through the port using Apple Configurator or a Thunderbolt hub
  viewer application.
  - Not readable: fail manually as a port fail. Place red tape on the
    machine and write "port" on the tape. Stop here.
  - Readable: continue.
- **Charging and holding charge:** continue to Step 3.

### 3. Check whether DFU recovery is required

If the machine arrives already erased and shows the Hello screen,
check the installed OS version: hold the power button while turning
the machine on to open startup options.

- **macOS version above 14.6:** DFU recovery is not required. Install
  using a USB installer drive.
- **macOS version 14.6 or below, or not erased:** continue to Step 4.

### 4. Enter DFU mode at the recovery station

1. Open the recovery application and log in.
2. Confirm the slot matching your numbered recovery cable is empty.
   If it is not empty, select the slot and clear it.
3. With the computer on, connect the recovery cable to the first port.
4. Hold the left Option and Control keys, the right Shift key, and
   the power button together for 10 seconds.
5. Release all keys except the power button. Continue holding the
   power button for a further 10 seconds.
6. Confirm the machine appears in the application: the slot matching
   the cable number displays the laptop name.

### 5. Run recovery

Start recovery. The process takes approximately 9 to 10 minutes and
completes with the machine erased and macOS installed at the most
recent supported version.


### 6. Test at the testing station

Move the recovered laptop to the testing station. Boot it from a
loaded OS USB drive, running either Sonoma 14.6 or Sequoia 15.5. The
drive carries the testing application, which QA tests the full device:

- Sound
- Screen
- Keyboard
- Trackpad
- Webcam
- Ports

The application also scans for locks and reports whether the laptop is
locked. 

- **Locked:** move the laptop to the locks cart. It is sent to the
  locks department for unlocking.
- **Test failure:** tag the machine, record the fail against the
  serial number, and route it onward.
- **Pass:** continue to Step 7.

### 7. Return to the Hello screen and hand over

After testing, restart into startup options and boot back to the
internal drive, bringing the laptop to the Hello screen. Place it back
in its labelled bag and hand it over to the grading department, where
it is graded based on the test results.

## Fail summary

| Condition | Action | Label |
| --- | --- | --- |
| Swollen battery | Manual fail, do not charge | Red tape across charging port |
| Battery does not hold charge | Manual fail | Battery fail |
| Port not readable in Apple Configurator / hub viewer | Manual fail | Red tape marked "port" |
| MDM enrolment or Activation Lock found at the testing station | Move to locks cart, sent to locks department | Lock label |

## Notes

- Charge before recovery. A machine with insufficient charge cannot
  enter recovery reliably and will fail and require re-handling.
- Clear the application slot before connecting a machine, so the
  device shown is the device connected.
- Machines already erased on macOS above 14.6 do not need a DFU
  recovery slot; use a USB installer drive.
