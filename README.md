# Minimum expected CNOT cost of affine readout randomisation for multiclass quantum classifiers

This archive accompanies the revised manuscript by Muazzam Ali, M. Usman Hashmi, Affan Ahmad, Gohar Mumtaz and Fahad Sabah. It contains the original data partitions, derived profile table, executable experiments, fitted models, exact certificates, repeat-level numerical results and eight figures in PNG and PDF with vector labels and a high-resolution heatmap. All outcomes are simulated. The experiment used no quantum processor or account credentials.

## Reproduce

Use a fresh extraction for regeneration because scripts overwrite their own results. The supplied copy contains completed outputs so the exact checks can be run before any training. From the folder containing this file, create an isolated Python 3.12 environment with the packages in requirements.txt. The original run used CPython 3.12.16 on Linux x86-64, one numerical worker per process. Python 3.12 can be invoked as python3.12 or via the launcher appropriate to your system.

    python3.12 -m venv .venv
    source .venv/bin/activate
    python -m pip install -r requirements.txt

Check the delivered files before running scripts, using a shell with sha256sum.

    sha256sum -c SHA256SUMS.txt

A quick audit of the saved numerical objects needs no model retraining or online service.

    python verify.py
    python labels.py
    python report.py
    python check_revision.py
    python manuscript_checks.py

For an end-to-end rerun, use a separate copy and execute the command below. This sets the thread counts, rebuilds the designs, trains the classifiers, runs the Qiskit checks, resamples the fixed and adaptive experiments, verifies the results and draws the figures.

    python run.py

A clean rerun needs only the Python sources and data/ in the same directory. The script creates results/ and figures/. Network access is only needed for package installation or source downloads. The most expensive stages are generic isometry synthesis and repeated multinomial sampling. Code uses fixed random seeds. Changes of solver, processor or numerical library can yield another optimal circuit distribution or different eigenspaces. The exact verifier checks feasibility and optimality independently of these choices. Alternative optimal solutions can change noisy-gate experiments. PDF creation dates can vary between runs.

## Additional checks for the revised results

The supplementary analysis in manuscript_checks.py recomputes the population disagreement breakdown, ten-update IBU contrasts, coverage and selective accuracy, trace range and line-graph certification counts. The run script includes this step. The report labels population disagreements after tie-breaking. The experiments, fitted models, original results and figure files are unchanged.

- In population.csv, flips counts disagreements after selecting the lowest index among tied winners. In profile_summary.csv, mean_gap and max_gap summarise the residual from the ideal balanced-channel formula. They do not measure the margin between the two largest class probabilities.
- In population_breakdown.csv, disagreements equal strict_reversals plus tie_break_losses. The preservation_failures column also includes ties resolved in favour of the ideal winner. A strict reversal can coincide with a tie between other classes. Do not add tied_maxima and strict_reversals. The full rows use the analytic balanced affine law checked against the stored circuits in experiment.py.
- In ibu_contrasts.csv, positive differences favour affine readout. Negative differences favour ten-update IBU. The ex2 subset excludes Cusco and Lagos. Each difference averages profiles within a repetition. The Monte Carlo standard error is the sample standard deviation across repetitions divided by the square root of the number of repetitions.
- In stress.csv, count population certificates once per profile and setting. The same population statistics appear in all five shot replicates.

## File guide

- synth.py enumerates the 20,160 binary maps by graph and fits the complete linear programme. A circuit is a sequence of [control, target] pairs, listed in application order. Bit 0 is least significant.
- certify.py --build constructs the three full rational witnesses. Running it without --build verifies the supplied witnesses. The dual is flattened by increasing nonzero input difference, then increasing nonzero image. The stored weights are rational strings. All cost and feasibility comparisons in the verifier use fractions.
- labels.py --build constructs the nine smaller witnesses. Running it without --build checks all twelve and recreates label_costs.csv. The extra files specify active XOR differences in the words field. The active digits for the main study are 0 to 9.
- compact.py enumerates the 451,584 left cosets per graph. compact_*.json gives one cheapest representative, a total-cost histogram and the number of ties. No exhaustive claim covers other constructions of size 15.
- train.py fits each amplitude map, the POVM and three classical controls. Its short keys opt and pen denote Optdigits and Pendigits. Model objects contain centres, width, the isometry W, held-out amplitudes, probabilities and labels. Arrays are NumPy NPZ files readable with allow_pickle=False. Scores and validation grids are CSV.
- quantum_check.py verifies ideal statevector probabilities on all inputs, circuits with explicit amplitude preparation and affine readout on the first 32 inputs per task, and generic decomposition on the first input per task. Qiskit JSON triplets give CNOT count, single-qubit gate count and depth. The last decomposition check starts from the exact input amplitude vector for the isometry.
- experiment.py computes the population channels, direct and randomised finite-shot counts at selected budgets, the sequential rule and cyclic comparisons. The two synthetic channels are excluded from the main profile table. The three selected profiles have invertible channels, so the additional budget experiment uses their ordinary inverse.
- panel.py simulates every profile at 64 shots and computes all-profile and sensitivity summaries. The inverse comparator uses a Moore–Penrose inverse. The column mask is an unused diagnostic of bitwise error rates and has no effect on predictions. The all, nonsingular and ex2 subsets contain 57, 56 and 55 profiles. The sensitivity exclusions were chosen after inspection.
- unfolding.py replays the original pseudorandom streams from panel.py. It checks all per-repetition reference counts for direct, BFA and affine predictions. It implements dense iterative Bayesian unfolding over the ten possible input labels, with a uniform initial prior and the true 16-by-10 response. Histograms are also used for the pseudoinverse baseline in panel.py. The method was added in revision. It uses the same shot budget and no true digit labels during updating.
- check_revision.py checks the reported summaries, repeats each update via explicit conditional probabilities on additional test histograms from all 57 profiles and verifies feature ranges, duplicate status and class counts. It rebuilds partition_audit.csv. These checks are computational and do not constitute an external research review.
- digest.py regenerates summary tables. stress.py repeats the gate stress experiment with five fresh replicates per setting, including compact cosets and the sufficient margin diagnostic. A fault replaces a pair with probability epsilon. Its numerical value is not a quoted device infidelity.
- verify.py recomputes effects, checks partition overlap and dual witnesses, compares explicit mask enumeration against the additive transfer calculation and reproduces the counterexample in gate_witness.csv. labels.py and report.py check the other designs, performance metrics and replicate contrasts. These audit commands regenerate the small derived tables.
- plots.py draws all figures from results. For example, python plots.py 3 regenerates just the terminal circuit diagram. The PNGs are 1,500 dpi at their native dimensions. Each PDF is a vector original.

## Map to the article

| Article item | Files under results/ unless noted |
| --- | --- |
| Table 1 and Figure 1 | data/optdigits.*, data/pendigits.*, data/profiles.csv and partition_audit.csv |
| Table 2 and Figure 2 | train.py, quantum_check.py, *_validation.csv, *_model.npz |
| Table 3 and Figure 3 | *_bench.csv, *_preds.npz, *_qiskit.json and certificate_full.json |
| Table 4 and Figure 4 | certificate_*.json, cost.csv, compact_*.json and cyclic_*.json |
| Table 5 and Figure 5 | label_costs.csv and partial_*.json plus full certificates |
| Table 6 and Figure 6 | population.csv, population_breakdown.csv, profile_summary.csv and data/profiles.csv |
| Table 7 and Figure 7 | *_panel.csv, panel_summary.csv, contrasts.csv and ibu_all.csv |
| Table 8 | ibu.csv, ibu_all.csv, ibu_ex2.csv, ibu_contrasts.csv and panel_summary.csv |
| Table 9 and Figure 8 | *_sequential.csv and sequential_summary.csv |
| Table 10 and the reversal | stress.csv, stress_summary.csv and gate_witness.csv |
| Table 11 | See the five original publications in the article and the direct comparisons in Tables 6–8. |

CSV metrics are fractions unless the field explicitly refers to a count, cost, percentage saving or percentage points (pp). Counts of ideal disagreements are distinct from errors against a digit label. Coverage includes every submitted query in its denominator. Selective accuracy includes accepted queries only. Repeated shots, profiles and queries do not furnish independent samples of authors, writers or processors. A calibrated inverse is computed classically. Equal shot counts do not imply equal elapsed time.

## Source data and attribution

The original UCI .tra, .tes and .names files are included unchanged. The derived feature arrays and models are saved separately. Both UCI collections are available under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/).

- E. Alpaydin and C. Kaynak (1998). [Optical Recognition of Handwritten Digits](https://doi.org/10.24432/C50P49). UCI Machine Learning Repository. [Source archive](https://archive.ics.uci.edu/static/public/80/optical+recognition+of+handwritten+digits.zip).
- E. Alpaydin and F. Alimoglu (1996). [Pen-Based Recognition of Handwritten Digits](https://doi.org/10.24432/C5MG6K). UCI Machine Learning Repository. [Source archive](https://archive.ics.uci.edu/static/public/81/pen+based+recognition+of+handwritten+digits.zip).

The derived data/profiles.csv table takes eight directional rates and descriptive fields from the fake backend JSON files distributed with [Qiskit IBM Runtime 0.43.1](https://pypi.org/project/qiskit-ibm-runtime/0.43.1/) by IBM and contributors. A copy of the distribution licence is in data/IBM_RUNTIME_LICENSE.txt. The modified tabulation is sorted by name, keeps all 59 eligible records and flags the later duplicate tuples cambridge_alt and lima. It is a set of historical parameter scenarios. Identically named live processors need not exhibit these rates. To regenerate the table without installing IBM Runtime, download the exact source wheel and use devices.py.

    python -m pip download --no-deps --only-binary=:all: qiskit-ibm-runtime==0.43.1
    python devices.py qiskit_ibm_runtime-0.43.1-py3-none-any.whl

The SHA-256 of the source wheel was 7448bb808589686079c50b097c804bbac738ad6a7ba30f8939164dcc99b4f625.

## Research status

Theoretical optimality is limited to the specified fixed-wire affine model. No claims of hardware execution, general predictive superiority or commercial deployment follow. OpenAI ChatGPT assisted with design, derivation, implementation, numerical checks, literature retrieval, plots and writing. The analysis is exploratory. Independent scientific review by the submitting authors is required before public submission.
