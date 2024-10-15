![HERON Logo](https://github.com/idaholab/HERON/blob/devel/logos/HERON_logo_full.png)
# HERON
HERON (Holistic Energy Resource Optimization Network) is a software framework to construct
workflows solving complex resource allocation problems to meet target economic
goals.

It leverages probabilistic analysis tool [RAVEN](https://github.com/idaholab/raven)
to run constructed workflows. HERON is a plugin for RAVEN.

# Publications
The following are a selection of technical reports, conference proceedings, and journal articles that may be of interest to users and developers of HERON, loosely in order of work performed.

### Technoeconomic Assessments
- [Evaluation of Hybrid FPOG Applications in Regulated and Deregulated Markets Using HERON](https://www.osti.gov/biblio/1755894-evaluation-hybrid-fpog-applications-regulated-deregulated-markets-using-heron)
- [HERON as a Tool for LWR Market Interaction in a Deregulated Market](https://www.osti.gov/biblio/1581179-heron-tool-lwr-market-interaction-deregulated-market) 
- [Evaluation of Hydrogen Production Feasibility for a Light Water Reactor in the Midwest](https://www.osti.gov/biblio/1569271-evaluation-hydrogen-production-feasibility-light-water-reactor-midwest) 
- [Economic Assessment of Nuclear Hybrid Energy Systems: Nuclear-Renewable-Water Integration in Arizona](https://www.osti.gov/biblio/1634115-economic-assessment-nuclear-hybrid-energy-systems-nuclear-renewable-water-integration-arizona) 
- [Economic analysis of a nuclear hybrid energy system in a stochastic environment including wind turbines in an electricity grid](https://www.osti.gov/biblio/1593858-economic-analysis-nuclear-hybrid-energy-system-stochastic-environment-including-wind-turbines-electricity-grid) 

### Synthetic History Generation
- [Correlated synthetic time series generation for energy system simulations using Fourier and ARMA signal processing](https://www.osti.gov/biblio/1603186-correlated-synthetic-time-series-generation-energy-system-simulations-using-fourier-arma-signal-processing) 
- [Synthetic wind speed scenarios generation for probabilistic analysis of hybrid energy systems](https://www.osti.gov/biblio/1361550-synthetic-wind-speed-scenarios-generation-probabilistic-analysis-hybrid-energy-systems) 

### See More
- [Integrated Energy Systems](https://ies.inl.gov/SitePages/Home.aspx)

# Installation

HERON is a RAVEN plugin, and so requires [installing RAVEN](https://github.com/idaholab/raven/wiki/installationMain).

Instructions for installing RAVEN plugins (including HERON) after RAVEN is installed can be found [on RAVEN's Plugins page](https://github.com/idaholab/raven/wiki/Plugins).

HERON also requires the RAVEN plugin [TEAL](https://github.com/idaholab/TEAL), which can be installed using the RAVEN plugin installation instructions above.

# Documentation

The HERON documentation can be compiled from TeX by navigating to HERON/doc and:
- Windows: run `make_docs.bat`
- OSX/Unix: run `make_docs.sh`.

The resulting user manual will be in the `pdfs` folder under `HERON/doc`. The resulting SQA documentation will be in the `sqa_built_documents` folder under `HERON/doc/sqa`.

# Stay Up to Date

HERON uses the Discussions tab on the HERON github repository to post news and other messages. 

We previously had an emailing list that has since been discontinued.

# Workshop Materials

See workshop documentation at [HERON/doc/workshop](https://github.com/idaholab/HERON/tree/devel/doc/workshop).
See workshop tests at [HERON/tests/workshop](https://github.com/idaholab/HERON/tree/devel/tests/workshop).

# For Developers

To run and access code coverage, see documentation for [code coverage](https://github.com/idaholab/HERON/wiki/Accessing-Code-Coverage).

# Other Examples

Examples of integration tests for HERON can be found at [HERON/tests/integration_tests](https://github.com/idaholab/HERON/tree/devel/tests/integration_tests).

# Citing HERON
HERON is included in the U.S. Department of Energy [CODE database](https://www.osti.gov/doecode/biblio/45038), which includes citation guidelines for several citation styles.
DOI:10.11578/dc.20200929.2
