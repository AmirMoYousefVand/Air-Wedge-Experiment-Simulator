# Air Wedge Experiment Simulator

Use interference fringes to measure a spacer and explore the optical flatness of two plates.

[Windows download](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases/latest) · [Release notes](RELEASE_NOTES.md) · [فارسی](#راهنمای-فارسی) · [Issues](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/issues)

![Air Wedge Experiment Simulator desktop interface](docs/preview.png)

## Download and run

1. Get [`Air_Wedge_Experiment_Simulator.exe`](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases/download/v1.0.0/Air_Wedge_Experiment_Simulator.exe) from [Releases](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases/latest).
2. Run it on Windows x64. The standalone build includes its Python runtime.
3. Switch languages from the window header, or open it from the [CFU laboratory](https://github.com/AmirMoYousefVand/Virtual-Physics-Laboratory).

## Features

- **Adjustable optical wedge** · Set spacer thickness, plate length, light source, film medium, and surface defect.
- **Interactive bench and eyepiece** · Move the microscope, inspect bright and dark fringes, and record positions with a vernier.
- **Measurements and lessons** · Fit fringe spacing, estimate spacer thickness, export CSV, and explore thin-film phase reversal.

English and Persian are available in the app, with a mirrored layout for Persian.

## Run from source

Use Python 3.11 or later on Windows.

```powershell
python -m pip install -r requirements.txt
python main.py
python -m unittest -v test_film
```

To generate the standalone executable, install PyInstaller and run `python -m PyInstaller --noconfirm Air_Wedge_Experiment_Simulator.spec`. The build output is in `dist/`.

## راهنمای فارسی

<div dir="rtl" lang="fa">

**شبیه‌ساز آزمایش گوه هوا**

از نوارهای تداخلی برای اندازه‌گیری ضخامت فاصله‌گذار و بررسی تختی دو تیغه استفاده کنید.

گوهٔ قابل تنظیم، چشمی و ورنیه، عیب سطح، برازش فاصلهٔ نوارها، برآورد ضخامت، خروجی CSV و آموزش تعاملی.

فایل [`Air_Wedge_Experiment_Simulator.exe`](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases/download/v1.0.0/Air_Wedge_Experiment_Simulator.exe) را از Releases دریافت کنید و در ویندوز ۶۴ بیتی اجرا کنید. زبان از سربرگ برنامه تغییر می‌کند.

کد برنامه تحت [مجوز MIT](LICENSE) منتشر شده است.

</div>

## License and credits

The application code is licensed under the [MIT License](LICENSE). The bundled fonts use the SIL Open Font License 1.1. See [Vazirmatn](assets/fonts/Vazirmatn-OFL.txt) and [Space Grotesk](assets/fonts/SpaceGrotesk-OFL.txt).


## Contributors and contact

Maintainer · **Amir Mohammad Yousefvand**, Farhangian University, Shahid Bahonar Campus, Arak.
Release engineering, interface refinements, verification and documentation assistance · **OpenAI Codex**.

Use [GitHub Issues](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/issues) for bugs, questions, and feedback.
