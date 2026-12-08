# EX 3: PLC Timers and Counters

## Aim
To use PLC timers and counters for delayed actuation and production counting.

## Learning Objectives
- Use TON timer for delayed output.
- Use CTU counter for counting events.
- Reset the counter and timer using control conditions.

## Required Components / Software
- PC with OpenPLC Editor/Runtime.
- Push button/digital simulator inputs.
- Optional lamps or simulator outputs.

## Theory
TON (on-delay) delays an output after its input becomes true.

CTU increments a count on a rising edge and can compare the accumulated value with a preset.

Both are fundamental building blocks for conveyor timing, machine delays and production counters.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| START | `%IX0.0` | Timer trigger |
| RESET | `%IX0.1` | Counter reset |
| SENSOR | `%IX0.2` | Count pulse |
| DELAYED_OUT | `%QX0.0` | Timer-controlled output |
| FULL | `%QX0.1` | Count-reached indication |

## Procedure
1. Create TON T1 with PT = T#5s.
2. Use T1.Q to control a lamp/output.
3. Create CTU C1 with PV = 10.
4. Pulse SENSOR ten times and observe Q.
5. Use RESET to clear the counter.

## Program / Logic

IEC 61131-3 style structured-text example for the same concept:

```iecst
VAR
    START : BOOL;
    RESET : BOOL;
    SENSOR : BOOL;
    DELAYED_OUT : BOOL;
    FULL : BOOL;
    T1 : TON;
    C1 : CTU;
END_VAR

T1(IN := START, PT := T#5s);
DELAYED_OUT := T1.Q;

C1(CU := SENSOR, R := RESET, PV := 10);
FULL := C1.Q;
```

For Ladder Logic, place the TON/CTU blocks on rungs and connect the same signals.

## Expected Output

- START ON -> after 5 s -> DELAYED_OUT ON.
- TEN valid SENSOR events -> FULL ON.
- RESET -> counter returns to zero.

## Practical Implementation / Results

### 1. Ladder Logic
<img width="1000" height="520" alt="download" src="https://github.com/user-attachments/assets/267f953b-f1d0-4139-b5db-08443c9220ed" />




### 2. Output verified

<img width="1000" height="527" alt="download" src="https://github.com/user-attachments/assets/7b549eaa-9b2c-4841-92d0-239a3c1d528e" />



## Result
Timer and counter functions are implemented and verified through simulated input events.
