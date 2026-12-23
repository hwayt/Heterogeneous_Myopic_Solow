# Heterogeneous-Agent Solow Model

What happens to an economy when households copy the saving rate of whichever neighbour consumes the most?

This is a simplified Python replication of Asano, Kolb, Heitzig and Farmer (2021), ["Emergent inequality and business cycles in a simple behavioral macroeconomic model"](https://doi.org/10.1073/pnas.2025721118), *PNAS* 118(27). It is a learning exercise, and the results are not intended to be novel.

## Key results

![Total capital with infrequent copying (tau = 1000)](figures/capital_infrequent.png)

![Total capital with frequent copying (tau = 5)](figures/capital_frequent.png)

- **Frequent copying (tau = 20):** We replicate the Asano et al finding that the economy oscillates around a _reasonably_ stable regime with a low savings rate and low consumption.
- **Infrequent copying (tau = 6000):** The economy oscillates around the golden rule.
- **Additional Finding:** 

**Why:** a household that saves less consumes more today, so frequent copying spreads low saving before its long-run cost appears. With infrequent copying, high savers have time to build up capital and out-consume the rest.

## Model

- N households supply equal labour and differ in their saving rates and capital.
- Output is Cobb-Douglas, and wages and interest equal marginal products.
- Each household updates at random times, on average once every tau periods. It copies its highest-consuming neighbour's saving rate, plus small noise.
- Initial saving rates are drawn uniformly from 0 to 2*alpha, so they average the golden rule rate, alpha.

**Simplifications:** 
- **Complete network:** every household is a neighbour of every other, so each one copies the highest consumer in the whole economy. The code accepts any network through the `neighbors` matrix.
- **Discrete time:** each period is split into 1/dt steps. With dt = 0.01, depreciation is 0.05% per step and the chance of updating is at most 0.2%, so this should closely approximate continuous time.

## Run it

    pip install -r requirements.txt
    jupyter notebook Results.ipynb

Parameters: N = 1000, alpha = 0.5, depreciation = 0.05, dt = 0.01, seed = 42. 

## Note on AI use

I wrote the model myself to understand it fully, using AI only for debugging.

## Acknowledgements

Thanks to the authors of the original model, which made for a very interesting replication exercise. Their code is available at [yukimasano/rck_abm](https://github.com/yukimasano/rck_abm).

This version was written independently using the paper's description.
