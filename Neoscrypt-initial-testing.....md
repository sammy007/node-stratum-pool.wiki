Neoscrypt builds fine, but all submitted shares are rejected "low".

**Share rejected: **

{"job":"5","ip":"192.168.100.181","worker":"C97NEwb7T7tLjGaiF58ZSQo8h49zqMtW1z","difficulty":30,"error":"low difficulty share of 0.000626959687381214"}

**ports:**

"diff": 5,
"varDiff": {
  "minDiff": 3,
  "maxDiff": 15,
  "targetTime": 15,
  "retargetTime": 90,
  "variancePercent": 30
}

**coin conf:**

{
    "name": "UFOCoin",
    "symbol": "UFO",
    "algorithm": "neoscrypt",
    "txMessages": false,
    "normalHashing": true,
    "peerMagic": "fcd9b7dd"
}