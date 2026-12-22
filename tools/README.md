# Profile graphics

`build.py` draws every SVG in `assets/` in the vstd.si palette (graphite #111416, burnt orange #f4691f, ice clay #e9ece8, teal #3d5a5c) with Geist, Geist Mono and Oxanium embedded, so GitHub renders them exactly.

```bash
pip install fonttools pillow
python3 tools/build.py
```

Edit the `PRODUCTS`, `OSS`, `SERVICES`, `WORK` and `PILLS` lists to change the cards. Source images are read from the local Victor Studios folders. The YepCodes cover lives in `tools/covers/yepcodes-cover.png`.
