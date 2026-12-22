# Heterogeneous-Agent Solow Model

What happens to an economy when households copy the saving rate of whichever neighbour consumes the most?

This is a simplified Python replication of Asano, Kolb, Heitzig and Farmer (2021), "Emergent inequality and business cycles in a simple behavioral macroeconomic model".

## Key results

![Total capital for short and long tau](figures/capital_by_tau.png)

- **Frequent copying (tau = 20):** .
- **Infrequent copying (tau = 6000):** .

**Why:** a household that saves less consumes more today, so frequent copying spreads low saving before its long-run cost appears. With infrequent copying, high savers have time to build up capital and out-consume the rest.

## Model

- N households supply equal labour and differ in their saving rates and capital.
- Output is Cobb-Douglas, and wages and interest equal marginal products.
- Each household updates at random times, on average once every tau periods. It copies its highest-consuming neighbour's saving rate, plus small noise.
- Initial saving rates are drawn uniformly from 0 to 2*alpha, so they average the golden rule rate, alpha.

**Simplifications:** [e.g. every household is connected to every other].

## Run it

    pip install -r requirements.txt
    jupyter notebook Results.ipynb

Parameters: N = 1000, alpha = 0.3, depreciation = 0.02, dt = 0.01, seed = 42.

## Note on AI use

I wrote the model myself to understand it fully, using AI only for debugging.
