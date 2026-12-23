# drift-aware-photonic-nn-calibration
Simulation code and data for task-sensitivity-guided sparse recalibration of photonic neural networks under thermal drift, using a low-rank Kalman filter.
Drift-Aware Calibration of Photonic Neural Networks

Simulation code, trained network parameters, and numerical results for the paper



Main results

Mean of 20 paired drift records. Each network has two layers and 480 interferometers. Values are accuracy (%) / calibration energy per record (mJ).

Policy	MNIST	Fashion-MNIST	CIFAR-10
Initial calibration only	48.35 / 0	41.87 / 0	26.06 / 0
Periodic full scan (12 ticks)	73.44 / 9.77	61.35 / 9.77	32.78 / 9.77
Proposed	77.15 / 6.63	65.34 / 6.59	33.91 / 6.61
Full scan at every tick	92.99 / 115.53	80.11 / 115.53	38.69 / 115.53
At nearly equal energy, the gain over the periodic scan on MNIST is 9.1 percentage points.
Shuffling the task weights at random lowers MNIST accuracy by 13.4 points.
The method loses its advantage under strong spatially uncorrelated drift or very noisy pilots.
Quick start
bash
git clone https://github.com/<username>/drift-aware-photonic-nn-calibration.git
cd drift-aware-photonic-nn-calibration
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

python validate.py               # check the archived results
python make_figures_ieee.py      # redraw Figs. 1-16 into figures_ieee/

Both commands use the archived results and finish in a few minutes at most. No data download is needed.

Files
File	Purpose
models.py	Network training, compilation into interferometer meshes, task sensitivities
simulate.py	Drift model, eight calibration policies, main benchmark
sweeps.py	13 one-factor sweeps and the 5 x 5 stress test
bound_checks.py	Numerical check of the error bounds
extra.py	Prediction error, cost sensitivity, and class accuracy
added_experiments.py	Equal-energy comparison and shuffled-weight control
validate.py	Consistency checks of all archived results
make_figures_ieee.py	Figures of the paper
fetch_data.sh	Download of the original image data sets (only for retraining)
chosen_config.json	Nominal simulation parameters
models/*.npz	Trained weights, mesh angles, sensitivities, and PCA features
figures_ieee/	Figs. 1-16 as PNG (600 dpi) and PDF
Result files
File	Content	Used in
main.csv, main_time.csv	Main benchmark, per record and per tick	Figs. 6-8, Tables V and VI
prediction.csv, phase_trace.csv	Phase estimates	Fig. 5
frontier.csv	Accuracy and energy for each write limit and scan interval	Fig. 9, Table VII
weighted_residual.csv, shuffled.csv	Task-weighted error and shuffled weights	Fig. 10
trace_*.npz	Full example records (seed 10000)	Fig. 11
sweeps.csv	One-factor sweeps	Figs. 12 and 13
interaction.csv	Joint drift and pilot-loss stress	Fig. 14
energy_sensitivity.csv	Alternative energy costs	Fig. 15
bound_checks.csv	Bounds and decision certificate	Fig. 16
development.csv, development_summary.csv	Selection of the write penalty	Section IV-E
training.csv	Clean accuracy of the networks	Table II
class_accuracy.csv	Class-wise accuracy, one record	Not shown in the paper

Main columns: accuracy (0 to 1), phase_rmse (estimation error, rad), residual_rmse (phase error after correction, rad), w_rmse (task-weighted residual, rad), energy_uJ or energy_mJ, probes, and updates (heater writes).

In the CSV files, Correlated KF uniform is the policy called "Uniform weights" in the paper, KF no coupling is "No coupling", and Full every step is "Full every tick".

Running the simulations again

These scripts overwrite the CSV files, so work on a copy.

bash
python simulate.py
python sweeps.py                 # slowest step
python bound_checks.py
python extra.py
python added_experiments.py

Reproducibility. The signs of the thermal eigenvectors depend on the linear-algebra library. On another machine, simulate.py and sweeps.py can therefore produce different drift records for the same seed; single records may change by several points. added_experiments.py avoids this by using the archived basis in archived_basis.npy and reproduces the accuracies in main.csv to numerical precision.

To retrain the networks, run bash fetch_data.sh and then python models.py. This replaces the files in models/.

Data sets

The original images are not redistributed. models/*.npz holds only 16 PCA features per image. MNIST, Fashion-MNIST, and CIFAR-10 belong to their creators; please cite them and follow their terms.

