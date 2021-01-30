{{Multiple issues|
{{Orphan|date=February 2019}}
{{COI|date=January 2019}}
}}

[[File:FML 3.jpg|thumb|Forest Modelling Lab. and 3D-CMCC-FEM]]

The '''3D-CMCC-FEM (''Three Dimensional - Coupled Model Carbon Cycle - Forest Ecosystem Model'')''' is the bio-geochemical, biophysical, mechanistic process-based model of the [https://www.forest-modelling-lab.com'''Forest Modelling Laboratory'''] at the '''National Research Council of Italy''' (CNR). The 3D-CMCC-FEM simulates [[forest]] growth and structure dynamics, as well as [[Carbon]], [[Nitrogen]], [[Energy]] and [[Water cycle]] at [[forest ecosystem]] scale on a daily time step. In the context of the scientific research on [[climate change]],<ref>{{Cite web|url=https://www.elsevier.com/books/climate-change/letcher/978-0-444-63524-2|title=Climate Change - 2nd Edition|website=www.elsevier.com|access-date=2019-02-03}}</ref> the model provides predictions, among the other things, on [[carbon sequestration]] in forest ecosystems, forest development, and [[carbon stock]] dynamics contributing to understand the mitigation role of forests and their management.

==Model description==
{{unreferenced section|date=January 2019}}
The '''3D-CMCC-FEM''' ([https://www.3d-cmcc-fem.com/ see its home page]) simulates the dynamics occurring both in homogeneous and heterogeneous forests with different plant species, also if simultaneously composed by [[evergreen]] and [[deciduous]], for different age (cohorts), tree diameter at breast height classes, and tree height classes <ref>{{Cite journal|last=Collalti|first=A.|first2=L.|last2=Perugini|first3=M.|last3=Santini|first4=T.|last4=Chiti|first5=A.|last5=Nolè|first6=G.|last6=Matteucci|first7=R.|last7=Valentini|date=2014|title=A process-based model to simulate growth in forests with complex structure: Evaluation and use of 3D-CMCC Forest Ecosystem Model in a deciduous forest in Central Italy|url=http://www.sciencedirect.com/science/article/pii/S0304380013004456|journal=Ecological Modelling|volume=272|pages=362–378|doi=10.1016/j.ecolmodel.2013.09.016|issn=0304-3800}}</ref>. The model is able to reproduce forests with a complex [[canopy structure]] composed by cohorts competiting with each other for light and water. The model simulates carbon, nitrogen, energy and water fluxes, the first in terms of [[gross]] and [[net]] [[primary production]] (GPP and NPP, respectively), partitioning and allocation in the main plant compartments (stem, branch, leaf, fruit, fine and coarse root, non-structural carbon). In the most recent versions, nitrogen fluxes and allocation, in the same carbon pools, are also reproduced. The 3D-CMCC-FEM also takes into account [[management practices]], as [[thinning]] and [[harvest]] (including replanting), to predict their effects on forest growth and carbon sequestration.

The '''3D-CMCC-FEM''' is a command line program, written in [[C (programming language)]] and divided into several subroutines each representing a specific eco-physiological process. To run the model, some input data are required. The meteorological forcing variables, on a daily time step, are represented by average: [[minimum and maximum air temperature]], [[shortwave radiation]], [[precipitation]], [[vapour-pressure deficit]] (or [[relative humidity]]). The model also needs some basic information to be initialised about soil, such as soil depth and [[Soil texture|texture]] (clay, silt and sand fractions), as well as the forest stand information referred to plant species, ages, diameters, heights and stand density. An additional input is represented by species-specific eco-physiological data for the model parameterization. The 3D-CMCC-FEM code is [[open]] and [[freely]] downloadable at [https://github.com/3D-CMCC-CNR-FEM/ github.com] under specific terms and conditions.

==Model history==
The '''3D-CMCC-FEM''' model has been primarily implemented by Dr. Alessio Collalti formerly both at [[Foundation Euro-Mediterranean Centre on Climate Change]] (CMCC), Division Impacts on Agriculture, Forest and Ecosystem Services, Viterbo Division (CMCC-IAFES-VT) and at the [[Tuscia University]] (UNITUS), Department for Innovation in Biological, Agro-food and Forest systems (UNITUS-DIBAF); and subsequently at the [[National Research Council]] (CNR),  Institute for Agricultural and Forestry Systems in the Mediterranean (CNR-ISAFOM) and UNITUS-DIBAF. During the years, several improved versions of the model have been developed. In the early version of 2014 only carbon cycle has been simulated, at monthly time step, reproducing fluxes and allocation in 3 main compartments (stem, leaf and root) subsequently increased to the 6 described above<ref>{{Cite journal|last=Merganicová|first=K.|first2=J.|last2=Merganic|first3=A.|last3=Lehtonen|first4=G.|last4=Vacchiano|first5=M.Z.O.|last5=Sever|first6=A.L.D..|last6=Augustynczik|first7=R.|last7=Grote|first8=I.|last8=Kyselova|first9=A.|last9=Mäkelä|first10=R.|last10=Yousefpour|first11=J.|last11=Krejza|first12=A.|last12=Collalti|first13=C.P.O.|last13=Reyer|date=2019|title=Forest carbon allocation modelling under climate change|url=https://academic.oup.com/treephys/article/39/12/1937/5622724|journal=Tree Physiology|volume=39|pages=1937–1960|doi=10.1093/treephys/tpz105.2019.11.21|issn=1758-4469 }}</ref>, while plant respiration was considered as a fixed fraction of GPP<ref>{{Cite journal|last=Collalti|first=A.|last2=Prentice|first2=I.C.|date=2019|title=Is NPP proportional to GPP? Waring's hypothesis 20 years on|url=https://academic.oup.com/treephys/article-abstract/39/8/1473/5423351?redirectedFrom=fulltext|journal=Tree Physiology|language=English|volume=39|issue=8|pages=1473–1483|doi=10.1093/treephys/tpz034}}</ref>. The 5.1 version of 2016<ref>{{Cite journal|last=Collalti|first=A.|last2=Marconi|first2=S.|last3=Ibrom|first3=A.|last4=Trotta|first4=C.|last5=Anav|first5=A.|last6=D'Andrea|first6=E.|last7=Matteucci|first7=G.|last8=Montagnani|first8=L.|last9=Gielen|first9=B.|last10=Mammarella|first10=I.|last11=Grunwald|first11=T.|last12=Knohl|first12=A.|last13=Berninger|first13=F.|last14=Zaho|first14=Y.|last15=Valentini|first15=R.|last16=Santini|first16=M.|date=2016|title=Validation of 3D-CMCC Forest Ecosystem Model (v.5.1) against eddy covariance data for 10 European forest sites|url=https://www.geosci-model-dev.net/9/479/2016/|journal=Geoscientific Model Development|language=English|volume=9|issue=2|pages=479–504|doi=10.5194/gmd-9-479-2016|issn=1991-959X|bibcode=2016GMD.....9..479C}}</ref><ref>{{Cite journal|last=Marconi|first=S.|last2=Chiti|first2=T.|last3=Nolè|first3=A.|last4=Valentini|first4=R.|last5=Collalti|first5=A.|date=2017|title=The Role of Respiration in Estimation of Net Carbon Cycle: Coupling Soil Carbon Dynamics and Canopy Turnover in a Novel Version of 3D-CMCC Forest Ecosystem Model|url=https://www.mdpi.com/1999-4907/8/6/220|journal=Forests|language=en|volume=8|issue=6|pages=220|doi=10.3390/f8060220}}</ref> has been characterised by the addition of nitrogen dynamics, non-structural carbon (NSC) and simulation of the processes at daily time scale and the explicit simulation of [[autotrophic respiration]]<ref name="Collalti et al., 2019">{{Cite journal|last=Collalti|first=A.|last2=Tjoelker|first2=M.G.|last3=Hoch|first3=G.|last4=Mäkelä|first4=A.|last5=Guidolotti|first5=G.|last6=Heskel|first6=M|last7=Petit|first7=G.|last8=Ryan|first8=M.G.|last9=Battipaglia|first9=G.|last10=Matteucci|first10=G.|last11=Prentice|first11=I.C.|date=2019|title=Plant respiration: Controlled by photosynthesis or biomass?|url=https://onlinelibrary.wiley.com/doi/full/10.1111/gcb.14857|journal= Global Change Biology|language=en-IT|volume=00|issue=0|pages=1-15|doi=10.1111/gcb.14857|issn=1365-2486}}</ref>. In the [https://www.isimip.org/impactmodels/details/1/ 5.3.3-ISIMIP] version of 2018,<ref>{{Cite journal|last=Collalti|first=A.|last2=Trotta|first2=C.|last3=Keenan|first3=T.F.|last4=Ibrom|first4=A.|last5=Bond‐Lamberty|first5=B.|last6=Grote|first6=R.|last7=Vicca|first7=S.|last8=Reyer|first8=C.P.O.|last9=Migliavacca|first9=M.|last10=Veroustraete|first10=F.|last11=Anav|first11=A.|last12=Campioli|first12=M.|last13=Scoccimarro|first13=E.|last14=Sigut|first14=L.|last15=Grieco|first15=E.|last16=Cescatti|first16=A.|last17=Matteucci|first17=G.|date=2018|title=Thinning Can Reduce Losses in Carbon Use Efficiency and Carbon Stocks in Managed Forests Under Warmer Climate|url=https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2018MS001275|journal=Journal of Advances in Modeling Earth Systems|language=en|volume=10|issue=10|pages=2427–2452|doi=10.1029/2018MS001275|issn=1942-2466|bibcode=2018JAMES..10.2427C}}</ref> the reproduction of atmospheric [[Carbon dioxide|CO<sub>2</sub>]] effects on the simulated processes and the dynamics related to plant mortality have been added explicitly as the effect on the [https://www.isimip.org/impactmodels/details/219/ 5.4-BGC] (and subsequents) versions of the model <ref>{{Cite journal|last=Collalti|first=A.|last2=Thornton|first2=P. E.|last3=Cescatti|first3=A.|last4=Rita|first4=A.|last5=Borghetti|first5=M.|last6=Nolè|first6=A.|last7=Trotta|first7=C.|last8=Ciais|first8=P.|last9=Matteucci|first9=G.|title=The sensitivity of the forest carbon budget shifts across processes along with stand development and climate change|journal=Ecological Applications|url=https://esajournals.onlinelibrary.wiley.com/doi/full/10.1002/eap.1837|language=en|volume=29|issue=2|pages=1-18|doi=10.1002/eap.1837|pmid=30549378|issn=1939-5582|year=2019}}</ref>, acclimation of leaf [[photosynthesis]] to increasing temperature is accounted following Kattge & Knorr (2007). In both versions, FEM and BGC , acclimation of autotrophic respiration is based on Smith & Dukes (2013). In the current version (v.5.4 and subsequent), to simulate plant photosynthesis, the [[Light Use Efficiency]] (LUE) approach has been substituted by the Farquhar, von Caemmerer and Berry (FvCB, Farquhar et al., 1980) approach as implemented in the DePury and Farquhar method (however, both versions can still be used depending on the choice of the user). The photosynthesis rate depends on nitrogen content in the leaves and [[RuBisCO]], the temperature leading enzyme kinetics, the [[maintenance respiration]] and the difference between internal and external partial pressure of CO<sub>2</sub>. The version which uses LUE approach is commonly denoted as the 'FEM' version, while the one which uses FvCB is denoted as BGC version. Recently, Dr. Carlo Trotta, within the EU Life Project OLIVE4CLIMATE, has developed a model version for Olive (''[[Olea europea]]'') orchards, namely '''3D-CMCC-OLIVE'''.

IMPORTANT NOTE: The latest stable and validated version is the <u>v.5.5-ISIMIP</u> which is property uniquely of the Forest Modelling Laboratory and is release open-access but under specific terms and conditions. We do not recommend to use and we claim no responsibility in using previous and/or not-tested versions released by third parties.

==Main simulated processes==
The main processes simulated by 3D-CMCC-FEM are constituted by:

*'''Photosynthesis (or Gross Primary Production, GPP)''', Version: '''BGC''': Farquhar, von Caemmerer and Berry (FvCB, Farquhar et al., 1980) approach as implemented in the DePury and Farquhar method; and, Version '''FEM''':  Light Use Efficiency approach (LUE, Monteith 1977)
*'''Carbon and Nitrogen allocation''' in different plant compartments (stem, branch, leaf, fruit, fine and coarse root, non-structural carbon);
*'''Non-Structural Carbon (NSC)''' dynamic;
*'''Autotrophic respiration (Ra)''', divided into maintenance (Rm) and growth respiration (Rg) components;
*'''Net Primary Production (NPP)''' is the result of GPP minus Autotrophic Respiration;
*'''Carbon balance'''
*'''Nitrogen balance'''
*'''Light interception, reflection and absorption'''
*'''Energy balance'''
*'''Rain interception and evaporation'''
*'''Leaf transpiration and Evapotranspiration'''
*'''Light and Water competition''' among different forest canopy layers and cohorts;
*'''Soil evaporation'''
*'''Snow formation, sublimation and melt'''
*'''Water balance''', simulated by a soil bucket layer model;
*'''Carbon woody stocks''' and '''Harvested Woody Products (HWP)''' production
*'''Plant mortality''', due to three main causes: age, crowding competition and reserve depletions (C-starvation).

==Model applicability==

*''Climate Change impacts scenarios''
*''Forest monitoring''
*''Adaptive and Business As Usual Management scenarios''

==Model future developments==
To improve the simulation of carbon (C) and nitrogen (N) cycles in the soil, the '''3D-CMCC SOIL''' module is under implementation by Dr. Daniela Dalmonech and Gina Marano. The module is constituted by a core that reproduces the key C- and N-dynamics<ref>{{Cite web|url=https://www.pearson.com/us/higher-education/program/Weil-Nature-and-Properties-of-Soils-The-15th-Edition/PGM219427.html|title=Nature and Properties of Soils, The, 15th Edition|website=www.pearson.com|language=en|access-date=2019-02-03}}</ref> related to litter and [[Soil organic matter|Soil Organic Matter]] (SOM) [[decomposition]], transformation in more recalcitrant organic compounds ([[Immobilization (soil science)|immobilization]]), nitrogen conversion in mineral form ([[Mineralization (soil science)|mineralization]]), plant nutrient uptake, nitrogen input to the inorganic pool ([[symbiotic biological nitrogen fixation]]), CO<sub>2</sub> emission in the atmosphere by [[heterotrophic respiration]] and the nutrient losses from the soil due to [[denitrification]] and [[Leaching (pedology)|leaching]]. The core will be subsequently integrated by the dynamics of [[Root mucilage|root exudate]] production and [[mycorrhiza]]e.

==Team lab. and collaborators==

*Alessio Collalti (Lab. Head and Principal Investigator)
*Carlo Trotta
*Alessio Ribeca
*Elisa Grieco
*Daniela Dalmonech
*Peter E. Thornton
*Andreas Ibrom
*Ettore D'Andrea
*Negar Razaei
*Giorgio Matteucci
*Corrado Biondo
*Giulia Mengoli (Ph.D. student)
*Gina Marano (Ph.D. student)

==Past students and external collaborators==

*Sergio Marconi
*Gaetano Pellicone 
*Lucia Perugini
*Angelo Nolè
*Angelo Rita
*Gabriele Guidolotti
*Giai Petit
*Tommaso Chiti
*Alessandro Anav

==Projects and model applications==
{{more citations needed|section|date=January 2018}}
The '''3D-CMCC-FEM''' has been applied to several European sites since its born (e.g.<ref>{{Cite journal|last=Collalti|first=A.|last2=Biondo|first2=C.|last3=Buttafuoco|first3=G.|last4=Maesano|first4=M.|last5=Caloiero|first5=T.|last6=Lucà|first6=F.|last7=Pellicone|first7=G.|last8=Ricca|first8=N.|last9=Salvati|first9=R.|last10=Veltri|first10=A.|last11=Scarascia Mugnozza|first11=G.|last12=Matteucci|first12=G.|date=2017|title=Protocollo di simulazione, calibrazione e validazione del modello 3D-CMCC-CNR-FEM: il caso studio del bacino altamente strumentato del Bonis in Calabria|url=http://foresta.sisef.org/abstract/?id=efor2368-014|journal=Forest@ - Journal of Silviculture and Forest Ecology|language=it-IT|volume=14|issue=1|pages=247|doi=10.3832/efor2368-014|issn=1824-0119}}</ref>)  constituted by [[Mediterranean climate|Mediterranean]], [[Temperate forest|temperate]], subalpine and [[boreal forests]], involving several plant species, as ''[[Picea abies]]'', ''[[Pinus laricio]]'', ''[[Fagus sylvatica]]'', ''[[Pinus pinaster]]'', ''[[Pinus sylvestris]]'', ''[[Quercus ilex]]'', ''[[Quercus robur]]'' and ''[[Quercus cerris]]''.

As at 2020 the 3D-CMCC-FEM is involved in the following national and international projects:

*'''[[Cost-Action PROCLIAS]]''' (Process-based models for climate impact attribution across sectors)
*'''PON-OT4CLIMA'''
*[https://www.lter-europe.net/projects/elter-plus '''eLTER-H2020'''] (Long-Term Ecosystem Research in Europe)
*[https://www.efi.int/membership/benefits/networkfund/firstcall '''FORMASAM'''] (EFI-funded, Forest Management Scenarios for Adaptation and Mitigation)
*[http://www.reform-mixing.eu/ '''REFORM'''] (REsilience of FORest Mixtures)
*[https://www.isimip.org/ '''ISIMIP'''] (The Inter-Sectoral Impact Model Intercomparison Project)
*[https://www.medscope-project.eu/the-project/ '''MEDSCOPE'''] (MEDiterranean Services Chain based On climate PrEdiction)
*[https://www.crescendoproject.eu/ '''CRESCENDO-H2020'''] (Coordinated research in Earth Systems and climate: experiments, knowledge, dissemination and outreach)
*[https://www.landsupport.eu/ '''LANDSUPPORT-H2020'''] (Development of Integrated Web-Based Land Decision Support System Aiming Towards the Implementation of Policies for Agriculture and Environmen)
*'''MADAMES''' (Mitigation and ADaptation Analysis for Mediterranean Ecosystem Services)


In the past years the 3D-CMCC-FEM has participated to the following national and international projects:

*'''Cost-Action PROFOUND'''
*'''PON-ALFORLAB'''
*'''Life OLIVE4CLIMATE'''
*'''ORIENTGATE'''
*'''KLAUS'''
*'''PRIN-CARBOTREES'''
*'''CarboItaly'''
*'''GEMINA'''
*'''CIRCE'''

==References==
{{reflist}}

==External links==

*https://www.forest-modelling-lab.com
*https://github.com/3D-CMCC-CNR-FEM
*https://www.isimip.org/impactmodels/details/219

==Follow us on==

*[https://www.facebook.com/groups/2052771268326401/ Facebook]
*[https://twitter.com/3D_CMCC_CNR_mod/ Twitter]

[[Category:Conceptual models]]
{{Source Wikipedia}}
