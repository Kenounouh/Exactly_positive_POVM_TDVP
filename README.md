# Exactly Positive Variational Dynamics of Open Quantum Systems in POVM Space

This repository have two variants of our codes:

- In the folder `TDVP_POVM`, one has the standard **POVM+TDVP** approach with positivity not guarantee using and RNN ansatz
- In the folder `positive_POVM_TDVP`, we have our newly introduced approach <a href="https://link.aps.org/doi/10.1103/q8p7-k7ms" target="_blank">in our paper</a> that uses **LDPO+POVM+TDVP** approach where posityivity is guarantee by construction using a tensor network.


## Content
This repository contains the following folders:
* **TDVP_POVM**: 

* **positive_POVM_TDVP**: an implementation of the RNN Wave Function for the finding of the ground state of the 1D non-Hermitian PT-symmetric Transverse-field Ising Model (NH TFIM).


To learn more about this approach, you can check out our paper on : [...]; ArXiv [...]

For further questions or inquiries, please feel free to send an email to lavoisier.wahkenounouh@mpl.mpg.de, egarc093@uottawa.ca. We are looking forward to future contributions.
## Dependencies
Our implementation works with the packages in the `requirements.txt` file. They can be installed by running:
```
pip install -r requirements.txt
```
## Clone repository

```
git clone https://github.com/Kenounouh/Many-Body-Neural-Network-Wavefunction-for-a-Non-Hermitian-Ising-Chain.git
cd Many-Body-Neural-Network-Wavefunction-for-a-Non-Hermitian-Ising-Chain
```

## Run
For simplicity all the NQSs where stored as jupyter notebooks.

## Citing
```bibtex
@article{q8p7-k7ms,
  title = {Exactly Positive Variational Dynamics of Open Quantum Systems in POVM Space},
 
}
```
## License
The [license](https://github.com/Kenounouh/Many-Body-Neural-Network-Wavefunction-for-a-Non-Hermitian-Ising-Chain/edit/main/LICENSE) of this work is derived from the BSD-3-Clause license. Ethical clauses are added to promote good uses of this code.
