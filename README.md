# Querfold

A demo app for [Zugvogel](https://github.com/Shreyas-Agarwal/zugvogel), which runs the analytical database DuckDB inside React Native apps. Everything happens on the phone, without a server.

- **Datasets:** browse public Parquet files and look into them.
- **Explorer:** one screen per feature, such as full-text search, vector search, remote files, streaming, fast inserts and data types.
- **Query:** write your own SQL. The app keeps a history.

**Status:** early, and tested on Android only. The iOS project is included, but has not been built since the app moved here.

## Run it

You need [mise](https://mise.jdx.dev) and a phone or emulator with Android 7 or newer.

```bash
export MISE_ENV=android
mise install
mise run android:setup   # once; installs the Android SDK and asks you to accept Google's licences
bun start                # in one terminal
bun run android          # in another
```

The first build takes 20 minutes or more, because `zugvogel` 1.0.0-alpha.0 compiles DuckDB. The next version downloads it already compiled.

## Change the icon

The icon is drawn in `icon/icon.svg`, with a version for 40 px and below in `icon/icon-small.svg`. After a change, write every size for Android and iOS again. This needs Google Chrome:

```bash
node icon/export.mjs
```

## Credits and licence

The app began as the example app of [react-native-duckdb](https://github.com/pranshuchittora/react-native-duckdb) by [Pranshu Chittora](https://github.com/pranshuchittora), and later of Zugvogel, its fork. The earlier history is in [Zugvogel's repository](https://github.com/Shreyas-Agarwal/zugvogel/commits/main/example). Querfold is maintained by Shreyas Agarwal.

The original code is under the [MIT License](LICENSE-MIT). Later work is under either the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), at your option. Taking the MIT option covers the whole app.

DuckDB is a trademark of the DuckDB Foundation. This is an independent project, not affiliated with or endorsed by the Foundation.
