# Paired-network experiments

Input: Subjects, brain-region selections, edge directions, normalization, alpha, delays, proxy definition and individual parameters.

Workflow: Build the network in this project, then call braintwinlab.simulate_network(). The core does not choose study topology or renormalize the final network.

Output: Final network files, seed-level simulations, FC/IBS summaries and response maps.

Status: framework only; no scientific implementation yet.
