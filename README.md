# Air Wedge Experiment Simulator

[Open in browser](https://amirmoyousefvand.github.io/Air-Wedge-Experiment-Simulator/?lang=en) · [Windows releases](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases) · [فارسی](README-fa.md) · [Release guide](RELEASE_NOTES.md)

An interactive equal-thickness interference lab. Observe fringes between tilted plates, estimate a spacer thickness from microscope readings, and see how local optical flatness defects distort the pattern.

![Browser workbench screenshot](docs/web-en.png)

Desktop preview · [PNG](docs/preview.png)

- [Start using the laboratory](#start-using-the-laboratory)
- [Capabilities](#capabilities)
- [How the model works](#how-the-model-works)
- [Suggested lab procedure](#suggested-lab-procedure)
- [Source and build](#source-and-build)
- [License and assets](#license-and-assets)
- [Contributors](#contributors)
- [Support and repository](#support-and-repository)

## Start using the laboratory

### Browser

The static site runs directly in a current browser with no installation. It adapts to phones, tablets and desktops in portrait and landscape. Use the language control for Persian RTL or English LTR. Drag the marked schematic controls by touch or mouse, or use the corresponding keyboard and numeric inputs.

Open the [Classic Persian tab](https://amirmoyousefvand.github.io/Air-Wedge-Experiment-Simulator/?lang=en&view=classic) to use the original experiment, instruments, measurements and lessons directly within the browser workbench. The [full-page original](https://amirmoyousefvand.github.io/Air-Wedge-Experiment-Simulator/air-wedge.html) is also available.

For development or offline review, run `python -m http.server 8000 --directory docs` · [localhost:8000](http://localhost:8000/)


### Windows

Download [`Air_Wedge_Experiment_Simulator.exe`](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases/download/v1.0.0/Air_Wedge_Experiment_Simulator.exe) · [v1.0.0](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/releases/tag/v1.0.0)

Run the downloaded EXE on 64-bit Windows. The portable build includes its runtime.

## Capabilities
- **Optics.** Plate length and spacer thickness, adjustable wavelength and refractive index, sampled white-light fringes, and reflection/transmission modes.
- **Apparatus.** Adjustable spacer, plate length, source and scanning microscope with touch or mouse manipulation on the schematic and numerical alternatives.
- **Eyepiece and instruments.** Crosshair, zoom, enlarged view, vernier and a minimum finder. View the center-line intensity and relative phase of the interfering components.
- **Flatness.** Add a localized bump or depression, inspect distorted contours or multiple crossings, and compare a run against the ideal linear wedge.
- **Measurement.** Record indexed fringe positions, generate practice rows, fit position against order, compare paired differences and save CSV.
- **Teaching.** Guided setup, applications, uncertainty and optical flatness. The original Persian HTML keeps its simulation, wave/bench, lab data, calculations and theory tabs plus article and slide activities.

Desktop spacer presets include foil, hair, paper and copper wire. Its six tabs cover the microscope, apparatus, intensity and waves, measurements, calculations and presentation. Lab fits work best with multiple well-separated orders recorded at one geometry.




## How the model works

Two plates meet at $x=0$; at $x=L$ a spacer holds them apart by $d$. In the ideal wedge $t(x)=dx/L$ and $	heta=rctan(d/L)$. One relative reflection phase inversion gives dark reflected fringes at $2nt=m\lambda_0$, separated by $eta=\lambda_0L/(2nd)$. The fitted slope of position versus order is $eta$. With known $\lambda_0,L,n$ it gives $d$, or with known $d$ it gives the wavelength.

An added localized thickness perturbation changes equal-thickness contours. The model uses a Gaussian bump/depression and chooses the center-line minimum near the ideal order when there are multiple candidates. A fit across visibly distorted fringes need not recover the true spacer. The wave demonstration uses normally incident beams and displayed intensities are normalized.

[Interference in thin films](https://openstax.org/books/university-physics-volume-3/pages/3-5-interference-in-thin-films)


## Suggested lab procedure

Choose reflected light, enter the wavelength and plate length, then record several dark orders across the field. Fit the slope and compare your estimate with the spacer setting. Repeat on the same geometry with a local defect to see how the measurements and residuals change.

## Source and build

`physics/film.py` implements wedge geometry, the thickness perturbation, minimum search and regression. `ui/` handles rendering, input and lessons. `docs/air-wedge.html` is the renamed and adapted original Pages workbench.

Use Python 3.11 with Tk available. These commands install the listed dependencies in a local virtual environment:

```powershell
git clone https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator.git
cd Air-Wedge-Experiment-Simulator
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python main.py
.venv\Scripts\python -m unittest -v test_film
```

To rebuild the Windows executable:

```powershell
.venv\Scripts\python -m pip install pyinstaller
.venv\Scripts\python -m PyInstaller --noconfirm Air_Wedge_Experiment_Simulator.spec
```

Output files are placed under `dist/`.


## License and assets

The application code is distributed under the [MIT License](LICENSE). Vazirmatn and Space Grotesk are distributed under the SIL Open Font License 1.1. Browser dependencies retain their notices under `docs/web-assets/`.

## Contributors

- **Amir Mohammad Yousefvand** — project author and maintainer.
- **OpenAI Codex** — web implementation, documentation and verification assistance.

## Support and repository

Use [GitHub Issues](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator/issues) to provide reproduction steps, locale, OS/browser version, viewport size and expected behavior. [Project repository](https://github.com/AmirMoYousefVand/Air-Wedge-Experiment-Simulator)
