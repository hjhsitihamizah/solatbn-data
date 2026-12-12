# SolatBN prayer time data

This repository holds the prayer timetable that the SolatBN app downloads.

## Files

- `times-2026.json` has December 2026, taken from the MORA/KHEU Taqwim 2026.
- Add `times-2027.json` when the 2027 Taqwim is published.

## Format

```json
{
  "year": 2026,
  "source": "MORA/KHEU Taqwim 2026",
  "timezone": "Asia/Brunei",
  "base_district": "brunei-muara",
  "offsets_minutes": { "brunei-muara": 0, "temburong": 0, "tutong": 1, "belait": 3 },
  "updated": "2026-12-12",
  "days": {
    "2026-12-12": {
      "imsak": "04:45", "subuh": "04:55", "syuruk": "06:18", "dhuha": "06:43",
      "zohor": "12:15", "asar": "15:37", "maghrib": "18:09", "isyak": "19:24",
      "hijri": "2 Rejab 1448"
    }
  }
}
```

- Times use the 24-hour clock in Brunei time and are for Brunei-Muara and Temburong.
- For other districts, add the offset in minutes: Tutong +1, Belait +3.
- The Hijri date changes at Maghrib.

## Yearly update

1. Get the new Taqwim PDF from MORA.
2. Convert it into `times-YYYY.json` in the same format.
3. Upload it here and commit it.
4. Change `updated` to the date of the change.

The app picks up the new file the next time it checks, with no app-store update needed.

## Link the app reads

`https://raw.githubusercontent.com/<your-username>/solatbn-data/main/times-2026.json`

## App settings (config.json)

The app reads `config.json` each time it opens.

- `min_version`: any app older than this shows a full-screen "Please update" message and can't be used until the user updates. This is a **hard update**: use it only for serious problems, such as wrong prayer times.
- `latest_version`: any app older than this shows a "New version available" banner that the user can dismiss. This is a **soft update**: use it for new features, such as a widget.
- `update_message` and `force_message`: the wording of those two messages.
- `app_store_url`: replace `YOUR_APP_ID` once the app is live on the App Store.
- `timetable_file`: which timetable file the app should load.

Example: after releasing 1.1 with a widget, set `"latest_version": "1.1"` and keep `"min_version": "1.0"`.
