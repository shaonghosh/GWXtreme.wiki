GWXtreme is a scalable, hierarchical neutron star (NS) equation of state (EoS) inference framework that can constrain the EoS from multiple GW observations while incurring a very low computational cost per event [[1](#[1]),[2](#[2])]. It implements accelerated EoS inference through the re-use of information from single-event EoS agnostic parameter estimation (PE) runs (that are carried out for generating catalogs regardless of EoS inference), by means of kernel density estimation (KDE). It can perform EoS model selection with a latency of a few minutes per event per EoS model [[1](#[1])]. On the other hand, it can empirically constrain the EoS pressure-density relation by computing credible intervals using phenomenological parametrizations of the EoS such as the spectral and piecewise polytropic parametrizations, with a latency of 10 hours to a day for order 16 events [[2](#[2])]. This makes GWXtreme a strong candidate for hierarchical EoS inference in O4. Following is a brief description of GWXtreme's approximation scheme.

## Evidence and Posterior computation

Joint evidence $\mathcal{Z}$ of an EoS model $\mathcal{E}$ given GW data $\vec{d}$ from $N_{obs}$ events[[1](#[1])]:

$$
\mathcal{Z}(\vec{d}|\mathcal{E})= \prod_i^{N_{obs}}\int_0^1 dq K_i(q,\tilde{\Lambda}_{\mathcal{E}}(\bar{\mathcal{M}_i},q))
$$

where $K_{i}$ is the KDE of the EoS agnostic posterior $p(q,\tilde{\Lambda}|d_{i})$ ,and $\bar{\mathcal{M}}i$  the mean of the chirp mass posterior $p(\mathcal{M}|d_i)$ and $\tilde{\Lambda}_{\mathcal{E}}(\bar{\mathcal{M}_i},q)$ is the deterministic functional form for the tidal parameter $\tilde{\Lambda}$ imposed by the EoS model $\mathcal{E}$.

Posterior distribuion of the EoS hyper-parameters $\vec{\gamma}$ given $\vec{d}$ [[2](#[2])]: 

$$
p(\vec{\gamma}|\vec{d})\propto p(\vec{\gamma}) \prod_i^{N_{obs}}\int_0^1 dq K_i(q,\tilde{\Lambda}(\bar{\mathcal{M}_i},q,\vec{\gamma}))
$$

where, $p(\vec{\gamma})$ encodes our apriori knowledge based on nuclear physics and observations and $\tilde{\Lambda}(\bar{\mathcal{M}_i},q,\vec{\gamma})$ is the EoS imposed deterministic relationship between mass and tidal parameters, only this time conditional on the EoS hyper-parameters.

## Real events (GW170817 and GW190425)

**Comparison with un-approximated inference by LALInference (for 170817):**
### Model seelection [[1]](#[1])

### Parametrized EoS inference [[2]](#[2])

## Simulation Study

### Model seelection [[1]](#[1])

### Parametrized EoS inference [[2]](#[2])



## Running the Code










### References
<a name="[1]">[1]</a> Ghosh, Liu and Creighton *et. al.*, [Phys. Rev. D 104, 083003 (2021)](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.104.083003)

<a name="[2]">[2]</a> Ray, Camilo and Ghosh *et. al.*, [Phys.Rev. D 107, 043035 (2023)](https://journals.aps.org/prd/abstract/10.1103/PhysRevD.107.043035)