# tfbs-ml
Evaluating the performance of Fourier spectra features using classical machine learning algorithms for TFBS classification

## Set-up Guide
Conda is necessary to install the dependencies. The required packages are found in `env.yml`. To reproduce the project, run the following commands:

```bash
git clone https://github.com/neotechz/tfbs-ml.git
cd tfbs-ml
./setup.sh
conda env create -f env.yml
conda activate tfbs-ml
```

Make sure that your notebook kernel uses the environment before running the notebooks. It is recommended to run the notebooks interactively via an IDE. Alternatively, run the following commmands:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01-eda.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/02-model.ipynb
```

This will download the necessary data used in the project and reproduce the models already present in the repository.