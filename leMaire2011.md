

# Report for study: leMaire2011

## Contact Information

**Data contributor:** Guerric le Maire

**Email:** guerric.le_maire@cirad.fr

**Address:**

- CIRAD, UMR Eco&Sols, 2 Place Viala - bat 12, 34060 Montpellier Cedex 02, France

## Data source

**Citation:** le Maire G, Marsden C, Verhoef W, Ponzoni FJ, Lo Seen D, Bégué A, Stape J and Nouvellon Y (2011). 'Leaf area index estimation with MODIS reflectance time series and model inversion during full rotations of Eucalyptus plantations.' Remote Sensing of Environment, 115(2), pp. 586-599.

**DOI:** [10.1016/j.rse.2010.10.004](http://doi.org/10.1016/j.rse.2010.10.004)

**Abstract:** The leaf area index (LAI) of fast-growing Eucalyptus plantations is highly dynamic both seasonally and inter-annually, and is spatially variable depending on pedo-climatic conditions. LAI is very important in determining the carbon and water balance of a stand, but is difficult to measure during a complete stand rotation and at large scales. Remote-sensing methods allowing the retrieval of {LAI} time series with accuracy and precision are therefore necessary. Here, we tested two methods for LAI estimation from MODIS 250m resolution red and near-infrared (NIR) reflectance time series. The first method involved the inversion of a coupled model of leaf reflectance and transmittance (PROSPECT4), soil reflectance (SOILSPECT) and canopy radiative transfer (4SAIL2). Model parameters other than the LAI were either fixed to measured constant values, or allowed to vary seasonally and/or with stand age according to trends observed in field measurements. The LAI was assumed to vary throughout the rotation following a series of alternately increasing and decreasing sigmoid curves. The parameters of each sigmoid curve that allowed the best fit of simulated canopy reflectance to MODIS red and NIR reflectance data were obtained by minimization techniques. The second method was based on a linear relationship between the LAI and values of the GEneralized Soil Adjusted Vegetation Index (GESAVI), which was calibrated using destructive LAI measurements made at two seasons, on Eucalyptus stands of different ages and productivity levels. The ability of each approach to reproduce field-measured LAI values was assessed, and uncertainty on results and parameter sensitivities were examined. Both methods offered a good fit between measured and estimated LAI (R2=0.80 and R2=0.62 for model inversion and GESAVI-based methods, respectively), but the GESAVI-based method overestimated the LAI at young ages.

## Overview of data provided

The dataset includes records for 97 individuals from 1 species belonging to 1 family(ies), presenting 1 functional type(s), growing in 1 condition(s) within 1 major type(s) of habitat, with data included for the following variables:


|Variable           |Label                               |Units                      |N           |Min              |Median          |Max            |
|:------------------|:-----------------------------------|:--------------------------|:-----------|:----------------|:---------------|:--------------|
|latitude           |Latitude                            |deg                        |97          |-22              |-22             |-22            |
|longitude          |Longitude                           |deg                        |97          |-48              |-48             |-47            |
|age                |Age                                 |yr                         |97          |0.82             |3.4             |5.3            |
|a.lf               |Leaf area                           |m<sup>2</sup>              |97          |1.2              | 23             | 79            |
|a.ssba             |Sapwood area at base                |m<sup>2</sup>              |41          |0.0012           |0.0045          |0.02           |
|a.stbh             |Stem area at breast height          |m<sup>2</sup>              |97          |0.00065          |0.0088          |0.034          |
|a.cp               |Crown area                          |m<sup>2</sup>              |29          |  3              |7.2             | 12            |
|h.t                |Height                              |m                          |97          |3.8              | 17             | 27            |
|h.c                |Height to crown base                |m                          |97          |0.31             | 10             | 21            |
|d.bh               |Dbh                                 |m                          |97          |0.029            |0.11            |0.21           |
|h.bh               |Height of d.bh measurement          |m                          |97          |1.3              |1.3             |1.3            |
|d.cr               |Crown width                         |m                          |29          |1.9              |  3             |  4            |
|c.d                |Crown depth                         |m                          |97          |1.9              |6.2             |9.6            |
|m.lf               |Leaf mass                           |kg                         |97          |0.12             |2.6             |9.3            |
|m.br               |Branch mass                         |kg                         |17          |1.8              |8.6             | 25            |
|ma.ilf             |Leaf mass per area                  |kg m<sup>-2</sup>          |97          |0.07             |0.12            |0.49           |
|r.st               |Wood density                        |kg m<sup>-3</sup>          |15          |453              |516             |571            |

![plot of chunk world_map](figure/leMaire2011__world_map-1.png) 

And locally within the country:

![plot of chunk country_map](figure/leMaire2011__country_map-1.png) 

The sites sampled are:


|Location    |Longitude  |Latitude   |Vegetation                |
|:-----------|:----------|:----------|:-------------------------|
|Mogi Guacu  |-46.96551  |-22.35300  |Tropical seasonal forest  |
|Mogi Guacu  |-47.07720  |-22.12377  |Tropical seasonal forest  |
|Brotas      |-48.14363  |-22.20420  |Tropical seasonal forest  |
|Brotas      |-48.14585  |-22.22862  |Tropical seasonal forest  |
|Brotas      |-48.05120  |-22.20017  |Tropical seasonal forest  |
|Brotas      |-48.13749  |-22.21696  |Tropical seasonal forest  |
|Brotas      |-48.09957  |-22.25313  |Tropical seasonal forest  |

The growing conditions of sampled plants was:


|Location    |Grouping                  |growingCondition    |
|:-----------|:-------------------------|:-------------------|
|Mogi Guacu  |Variable = Sept2008meas   |plantation managed  |
|Brotas      |Variable = Sept2008meas   |plantation managed  |
|Brotas      |Variable = March2008meas  |plantation managed  |

## Species sampled


|Species                                            |Family     |Pft                   |
|:--------------------------------------------------|:----------|:---------------------|
|Eucalyptus urophylla * Eucalyptus grandis (clone)  |Myrtaceae  |evergreen angiosperm  |

## Methods used

**Sampling strategy**: Six to ten trees were sampled for each stand at each date. Before each sampling campaign height and DBH were measured on three permanent plots. The diameter distribution was divided into 6-10 classes, and one tree per class was randomly selected outside the permanent plots.

**Leaf area**: Destructive measurements: All leaves of each of three crown sections (lower, middle and upper) were removed, and weighed. Twenty-five leaves were randomly  selected in each section, and their fresh mass and area were immediately measured. These leaves were then dried at 65.8C to constant weight, and their dry weights were used in conjunction with their measured area to calculate specific leaf area for each crown section. The foliage dry weight of each crown section was calculated from the foliage fresh weight and the dry to fresh weight ratio of the sub-samples. The leaf area of each crown section was calculated as the product of foliage dry weight and specific leaf area. Tree leaf area was obtained by summing the leaf area of the three crown sections.

**Stem cross sectional area**: Stem cross sectional area of each tree was calculated from circumference at breast height measurement.

**Height**: Sampled trees were felled and measured for total height and height to crown base.

**Biomass**: Only the living branches and leaves mass was measured. Fresh mass of each component was measured on the field. Component biomass was sub-sampled to evaluate the dry matter content: about 25% of branch compartment and 25 leaves by level within the crown (bottom, middle, top). Aliquots were weighed before and after drying at 65degC to constant weight. The dry weight of each component was calculated from measured fresh weight and the dry to fresh weight ratio of the sub-samples.

**Traits**: Wood density was measured with trunk disks, approximately 3 cm thickness (with bark), cut at 0.1 and 1.3 m (breast height), as well as at 25%, 50%, 75% and 100% of tree height up to the base of the crown. Basic density was determined for each disk using the maximum moisture content method. Sapwood area were visually delimited on thin trunk disks at tree base.

**Growth environment**: Meteorological variables (rainfall, air temperature and relative humidity, wind speed and direction, radiation) were measured on automatic wether stations close to the fields. Inside each plots, the 6-10 sampled trees were selected in function of their size to cover the entire DBH range: the DBH is therefore a criteria of dominance. Inventory data of the distributions of tree sizes in the stand are available upon request.

**Other variables**:  Age of trees were calculated from planting date obtained from the management company. The numbering of the tree is related to the tree light environments - see le Maire et al. 2011 [doi:10.1016/j.rse.2010.10.004] and Marsden et al. 2010 [doi:10.1016/j.foreco.2009.07.039].

**Year collected**: 2008

**Acknowledgements**: C. Marsden (SupAgro, Eco&Sols, Montpellier, France)

## Plots of data

This is how the study leMaire2011 fits in the entire dataset (grey). each colour represents a species. A legend of species names with colours is included at the end for reports with 1 < n < 20 species.

![plot of chunk variable_plots](figure/leMaire2011__variable_plots-1.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-2.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-3.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-4.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-5.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-6.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-7.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-8.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-9.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-10.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-11.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-12.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-13.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-14.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-15.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-16.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-17.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-18.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-19.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-20.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-21.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-22.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-23.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-24.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-25.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-26.png) ![plot of chunk variable_plots](figure/leMaire2011__variable_plots-27.png) 
