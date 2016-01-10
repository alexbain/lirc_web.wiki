Macros are the most powerful tool which distinguishes a universal remote on a raspberry pi from a standard universal remote from your electronic discounter. To improve this tool I'd suggest the following roadmap:

- extract the macro stuff to different source files to enhance modularisation and make it seperatly testable.
- allow macros to call macros to keep configuration DRY.
- introduce a mechanism to the macro engine to either process macros serial or in parallel.
- introduce state to the macro mechanism, so that one can switch between "watch DVD" and "play PS3" without turning the TV off and on. Configuration could read like that:
```
"macros": [
  { "name": "Turn on TV",
    "provides": "TV",
    "execute": [
        ["gpio", "SonyTV", 1],
        ["delay", 100],
        ["SonyTV-RC", "KEY_SOURCEHDMI1"]
     ]
  },
  { "name": "Turn on Receiver",
    "provides": "Receiver",
    "execute": [
        ["gpio", "Receiver", 1],
        ["delay", 300]
     ]
  },
  { "name": "Watch DVD",
    "requires": ["TV", "Receiver"],
    "execute": [
        ["gpio", "DVD", 1],
        ["delay", 300],
        ["MyReceiverRC", "KEY_INPUTDVD"]
     ]
  },
  { "name": "Power Off TV",
    "removes": "TV",
    "execute": [
        ["gpio", "SonyTV", 0 ]
     ]
  },
  { "name": "Power Off Receiver",
    "removes": "Receiver",
    "execute": [
        ["gpio", "Receiver", 0 ]
     ]
  },
  { "name": "Shut Down Home Cinema",
    "execute": [
        ["call", "Power Off Receiver"],
        ["gpio", "DVD", 0],
        ["call", "Power Off TV"],
    ]
  }
}

```