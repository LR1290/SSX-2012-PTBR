# Compatibility — v1.28.2

The registry rejected v1.28.1 because some strings are absent from its validation dataset. `TXT_AVA_OPT_OBJECTS` is absent from the official v0.4.2 port string table. Seven retro DLC board strings and two special gear strings were explicitly reported; other related retro DLC keys were excluded conservatively. No retained translation values were modified. The original v1.28.1 tag and standalone installer source remain unchanged. This release is a native strings-only package, not the standalone installer. Compatibility with the registry's exact game data requires its own check.

## Excluded keys (27)

- `TXT_AVA_OPT_OBJECTS`
- `TXT_BOARD_DLCEDDIE_DEFAULT_NAME`
- `TXT_BOARD_DLCELISE_DEFAULT_NAME`
- `TXT_BOARD_DLCKAORI_DEFAULT_NAME`
- `TXT_BOARD_DLCMAC_DEFAULT_NAME`
- `TXT_BOARD_DLCMOBY_DEFAULT_NAME`
- `TXT_BOARD_DLCPSYMON_DEFAULT_NAME`
- `TXT_BOARD_DLCZOE_DEFAULT_NAME`
- `TXT_DLCEDDIE_SPECIAL_GEAR_NAME`
- `TXT_DLCELISE_SPECIAL_GEAR_NAME`
- `TXT_DLCKAORI_SPECIAL_GEAR_NAME`
- `TXT_DLCMAC_SPECIAL_GEAR_NAME`
- `TXT_DLCMOBY_SPECIAL_GEAR_NAME`
- `TXT_DLCPSYMON_SPECIAL_GEAR_NAME`
- `TXT_DLCZOE_SPECIAL_GEAR_NAME`
- `TXT_RIDER_DLCEDDIE_DESC`
- `TXT_RIDER_DLCKAORI_DESC`
- `TXT_RIDER_DLCMAC_DESC`
- `TXT_RIDER_DLCMOBY_DESC`
- `TXT_RIDER_DLCZOE_DESC`
- `TXT_SUIT_DEFAULT_DLCEDDIE_NAME`
- `TXT_SUIT_DEFAULT_DLCELISE_NAME`
- `TXT_SUIT_DEFAULT_DLCKAORI_NAME`
- `TXT_SUIT_DEFAULT_DLCMAC_NAME`
- `TXT_SUIT_DEFAULT_DLCMOBY_NAME`
- `TXT_SUIT_DEFAULT_DLCPSYMON_NAME`
- `TXT_SUIT_DEFAULT_DLCZOE_NAME`
