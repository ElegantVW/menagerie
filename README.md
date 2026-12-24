# Menagerie — the steward 🐾

```
[] [] []
|  |  |
|  |  |
```

Local llama steward for faeOS. **Rust.** One GPU tenant, loopback mouths, RAM/VRAM budget. llama-server is a guest binary — Menagerie does not speak to the cloud.

For: waking Pixie / Kur / Imp / Magpie mouths on loopback. Not for: hosting models on the public internet, folding this into Pixie.

```
git clone git@github.com:ElegantVW/menagerie.git ~/menagerie
cd ~/menagerie && cargo test --offline && ./build.sh install --house
menagerie status all
menagerie ensure pixie
```

The old bash+Python steward stays on PATH until house-install parks it as `menagerie-face`. Go scaffold in this tree is frozen leftover — the live engine is the Rust ELF.

## Look

```
menagerie ensure pixie
menagerie status all
menagerie stop pixie
menagerie set pixie code <model>
menagerie slots pixie
menagerie models field <model> llm|vae|mmproj <value>
```

Every tenant speaks through named function slots (`chat`/`code`/`vision`/`image` for pixie, `llm`/`image` for imp, `llm` for kur and magpie); migration seeds them and `slots <app>` shows what each one eats. Models have a `kind` (`llm` / `vision` / `image` / `tts`). `ensure` will not spawn llama-server for image or tts. Image denoisers that need companions (qwen-image) carry `llm`/`vae` fields — set them with `models field`; they survive every registry write. Vision mouths pass `--mmproj`; missing projector fails loud. One GPU tenant: hop parks the resident mouth first.

## Laws

- Own tree. Not folded into Pixie.
- Registry `~/.config/pixie/menagerie.json` — same schema.
- Identity = pid + starttime + cmdline. Never kill a recycled PID.
- `cargo test` does not talk to a live llama-server.

## License

MIT — see [LICENSE](LICENSE).
