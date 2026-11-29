# GTAVI launcher for macOS

## Folder layout

```
/Volumes/GTA_VI/                      <- SSD, must be named exactly GTA_VI
└── XBOX/
    ├── GTA_VI_XBOX/                  <- game files (read-only)
    └── macOS/
        ├── app/                      <- Victory runtime (bin/victory.exe, runtime/)
        ├── GTAVI.app/                <- launcher app
        ├── PROFILS.txt               <- profile reference
        └── perf.conf.default         <- default profile copied on first launch
```

## License

This project is licensed under the [MIT License](LICENSE).

Victory, Wine, D3DMetal and all game files are not part of this repository. They remain under their own licences and must be obtained separately.
