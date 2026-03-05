# Eddy3D-Outdoor+ Documentation

A Grasshopper plugin for microclimate simulations.

The plugin is based on the urbanMicroclimateFoam (UMF) open-source solver based on OpenFOAM, developed by the Chair of Building Physics at ETH Zürich the Canada Research Chair Tier I in Multiscale Building Physics at Université de Sherbrooke, Canada.

Github repository: https://github.com/OpenFOAM-BuildingPhysics/urbanMicroclimateFoam
Gitlab repository: https://gitlab.ethz.ch/openfoam-cbp/solvers/urbanmicroclimatefoam

This project is partially funded by Perkins&Will Research. Their support has been instrumental in advancing this tool.

This project originated from the VIP - Surrogate Models for Urban Regeneration during Fall 2024. Visit the documentation for more details and view the final presentation.

## Components by Subcategory
### 1 | Meta
| Name | Description |
|---|---|
| <img src="images/SelectTemplate_icon.png" width="24" height="24" align="absmiddle"> [Select Template](components/SelectTemplate.md) | Load example Grasshopper definitions for common workflows.  Templates include microclimate simulations, outdoor comfort studies, and CFD analysis setups.  Version: 0.0.25.0 |

### Air
| Name | Description |
|---|---|
| <img src="images/AirRegion_icon.png" width="24" height="24" align="absmiddle"> [Air Region](components/AirRegion.md) | Create an air region for the UMCF case. OutdoorPlus |
| <img src="images/ABLCondition_icon.png" width="24" height="24" align="absmiddle"> [ABL Condition](components/ABLCondition.md) | Define atmospheric boundary layer settings for the air region. OutdoorPlus |

### Building
| Name | Description |
|---|---|
| <img src="images/BuildingRegion_icon.png" width="24" height="24" align="absmiddle"> [Building Region](components/BuildingRegion.md) | Create a building (solid) region for the UMCF case. |
| <img src="images/BuildingMeshSettings_icon.png" width="24" height="24" align="absmiddle"> [Building Mesh Settings](components/BuildingMeshSettings.md) | Configure mesh refinement for building regions. |
| <img src="images/BuildingMaterial_icon.png" width="24" height="24" align="absmiddle"> [Building Material](components/BuildingMaterial.md) | Select a building material by index and override its properties. |
| <img src="images/GmshMesh_icon.png" width="24" height="24" align="absmiddle"> [Gmsh Mesh](components/GmshMesh.md) | Creates a STL mesh from geometry using the gmsh application. Useful to create healthy mesh topologies for building elements. |

### Meta
| Name | Description |
|---|---|
| <img src="images/ZeroGradientValue_icon.png" width="24" height="24" align="absmiddle"> [Zero Gradient Value](components/ZeroGradientValue.md) | Create a zeroGradient Value. |
| <img src="images/UniformVectorValue_icon.png" width="24" height="24" align="absmiddle"> [Uniform Vector Value](components/UniformVectorValue.md) | Create a uniform vector Value. |
| <img src="images/CreateAddress_icon.png" width="24" height="24" align="absmiddle"> [Create Address](components/CreateAddress.md) | Create a MetaFOAM Address for entries and settings. |
| <img src="images/DeconstructSetting_icon.png" width="24" height="24" align="absmiddle"> [Deconstruct Setting](components/DeconstructSetting.md) | Deconstruct a Setting instance into its entries. |
| <img src="images/CreateEntryKey_icon.png" width="24" height="24" align="absmiddle"> [Create Entry Key](components/CreateEntryKey.md) | Create a MetaFOAM EntryKey from key segments. |
| <img src="images/EntryfromaKeyandValue_icon.png" width="24" height="24" align="absmiddle"> [Entry from a Key and Value](components/EntryfromaKeyandValue.md) | Create an Entry from address, key, and value (not yet implemented). |
| <img src="images/DeconstructFileContainer_icon.png" width="24" height="24" align="absmiddle"> [Deconstruct FileContainer](components/DeconstructFileContainer.md) | Deconstructs a FileContainer instance. |
| <img src="images/DeconstructRegion_icon.png" width="24" height="24" align="absmiddle"> [Deconstruct Region](components/DeconstructRegion.md) | Deconstruct a MetaFOAM Region instance. |
| <img src="images/ConstantValue_icon.png" width="24" height="24" align="absmiddle"> [Constant Value](components/ConstantValue.md) | Create a constant scalar Value. |
| <img src="images/DeconstructEntry_icon.png" width="24" height="24" align="absmiddle"> [Deconstruct Entry](components/DeconstructEntry.md) | Deconstructs an Entry instance. |
| <img src="images/Debugger_icon.png" width="24" height="24" align="absmiddle"> [Debugger](components/Debugger.md) | Internal debugging helper (not for general use). |
| <img src="images/CreateSetting_icon.png" width="24" height="24" align="absmiddle"> [Create Setting](components/CreateSetting.md) | Create a Setting from a list of entries. |
| <img src="images/CalculatedVectorValue_icon.png" width="24" height="24" align="absmiddle"> [Calculated Vector Value](components/CalculatedVectorValue.md) | Create a calculated vector Value. |
| <img src="images/UniformValue_icon.png" width="24" height="24" align="absmiddle"> [Uniform Value](components/UniformValue.md) | Create a uniform scalar Value. |
| <img src="images/CalculatedValue_icon.png" width="24" height="24" align="absmiddle"> [Calculated Value](components/CalculatedValue.md) | Create a calculated scalar Value. |

### Metrics
| Name | Description |
|---|---|
| <img src="images/CalcPET_icon.png" width="24" height="24" align="absmiddle"> [CalcPET](components/CalcPET.md) | Calculate PET (Physiological Equivalent Temperature) from environmental and personal inputs. |

### Simulation
| Name | Description |
|---|---|
| <img src="images/Weather_icon.png" width="24" height="24" align="absmiddle"> [Weather](components/Weather.md) | Read an EPW file and create a Weather object for the simulation. OutdoorPlus |
| <img src="images/CheckInstallEngine_icon.png" width="24" height="24" align="absmiddle"> [Check & Install Engine](components/CheckInstallEngine.md) | Check and install the CFD engine (BlueCFD, WSL, or Docker) and urbanMicroclimateFoam. OutdoorPlus |
| <img src="images/OpenFOAMList_icon.png" width="24" height="24" align="absmiddle"> [OpenFOAM List](components/OpenFOAMList.md) | Create an OpenFOAM list for file modification inputs. |
| <img src="images/ReadOpenFOAMCase_icon.png" width="24" height="24" align="absmiddle"> [Read OpenFOAM Case](components/ReadOpenFOAMCase.md) | Read an OpenFOAM case directory and list its file containers. |
| <img src="images/CheckMesh_icon.png" width="24" height="24" align="absmiddle"> [CheckMesh](components/CheckMesh.md) | Run the OpenFOAM checkMesh command for a case region. OutdoorPlus |
| <img src="images/SimulationSettings_icon.png" width="24" height="24" align="absmiddle"> [Simulation Settings](components/SimulationSettings.md) | Configure simulation control settings for UMCF. OutdoorPlus |
| <img src="images/GetProbes_icon.png" width="24" height="24" align="absmiddle"> [Get Probes](components/GetProbes.md) | Read probe results from a case and field. OutdoorPlus |
| <img src="images/SimulationMeshSettings_icon.png" width="24" height="24" align="absmiddle"> [Simulation Mesh Settings](components/SimulationMeshSettings.md) | Configure snappyHexMesh settings for the simulation. OutdoorPlus |
| <img src="images/PlotResiduals_icon.png" width="24" height="24" align="absmiddle"> [Plot Residuals](components/PlotResiduals.md) | Open the Streamlit residual viewer and the residuals folder. OutdoorPlus |
| <img src="images/CaseRun_icon.png" width="24" height="24" align="absmiddle"> [Case Run](components/CaseRun.md) | Prepare and run a UMCF case. OutdoorPlus |
| <img src="images/CheckGeometry_icon.png" width="24" height="24" align="absmiddle"> [Check Geometry](components/CheckGeometry.md) | Tests for buildings and trees for Eddy3D-OutdoorPlus simulation. |
| <img src="images/ParseCaseLogs_icon.png" width="24" height="24" align="absmiddle"> [Parse Case Logs](components/ParseCaseLogs.md) | Parses log files in a case folder and reports any FOAM errors. OutdoorPlus |
| <img src="images/Probing_icon.png" width="24" height="24" align="absmiddle"> [Probing](components/Probing.md) | Define probe points and run probing for a UMCF case. OutdoorPlus |
| <img src="images/DeconstructWeather_icon.png" width="24" height="24" align="absmiddle"> [Deconstruct Weather](components/DeconstructWeather.md) | Deconstruct a Weather object into hourly time series values. OutdoorPlus |
| <img src="images/ViewFactors_icon.png" width="24" height="24" align="absmiddle"> [ViewFactors](components/ViewFactors.md) | Configure the view-factor discretization for radiation modeling. OutdoorPlus |
| <img src="images/DeconstructCase_icon.png" width="24" height="24" align="absmiddle"> [Deconstruct Case](components/DeconstructCase.md) | Deconstruct a case instance and expose its regions and file containers. |
| <img src="images/UMCFCase_icon.png" width="24" height="24" align="absmiddle"> [UMCF Case](components/UMCFCase.md) | Create, read, and manage an OutdoorPlus (UMCF) case. OutdoorPlus |
| <img src="images/OpenFOAMDictionary_icon.png" width="24" height="24" align="absmiddle"> [OpenFOAM Dictionary](components/OpenFOAMDictionary.md) | Create an OpenFOAM dictionary for file modification inputs. |
| <img src="images/BoxDomain_icon.png" width="24" height="24" align="absmiddle"> [Box Domain](components/BoxDomain.md) | Define simulation domain extents and refinement padding. OutdoorPlus |
| <img src="images/TimingParameters_icon.png" width="24" height="24" align="absmiddle"> [Timing Parameters](components/TimingParameters.md) | Define simulation timing and optional weather-driven time series. OutdoorPlus |

### Terrain
| Name | Description |
|---|---|
| <img src="images/SoilMaterial_icon.png" width="24" height="24" align="absmiddle"> [Soil Material](components/SoilMaterial.md) | Define soil material properties for terrain layers. OutdoorPlus |
| <img src="images/TerrainSurfaceMaterial_icon.png" width="24" height="24" align="absmiddle"> [Terrain Surface Material](components/TerrainSurfaceMaterial.md) | Select a terrain surface material by index and override its properties. OutdoorPlus |
| <img src="images/Grass_icon.png" width="24" height="24" align="absmiddle"> [Grass](components/Grass.md) | Define grass patches and parameters for the terrain. OutdoorPlus |
| <img src="images/AdvancedTerrainMesh_icon.png" width="24" height="24" align="absmiddle"> [Advanced Terrain Mesh](components/AdvancedTerrainMesh.md) | Generate a multi-resolution terrain mesh from input geometry with a solid base. OutdoorPlus |
| <img src="images/TerrainRegion_icon.png" width="24" height="24" align="absmiddle"> [Terrain Region](components/TerrainRegion.md) | Create a terrain region with materials and depth settings. OutdoorPlus |
| <img src="images/TerrainMeshSettings_icon.png" width="24" height="24" align="absmiddle"> [Terrain Mesh Settings](components/TerrainMeshSettings.md) | Configure mesh settings for terrain and underground regions. OutdoorPlus |

### Vegetation
| Name | Description |
|---|---|
| <img src="images/VegetationRegion_icon.png" width="24" height="24" align="absmiddle"> [Vegetation Region](components/VegetationRegion.md) | Create a vegetation region with properties and mesh settings. OutdoorPlus |
| <img src="images/VegetationProperties_icon.png" width="24" height="24" align="absmiddle"> [Vegetation Properties](components/VegetationProperties.md) | Define vegetation property coefficients for canopy modeling. OutdoorPlus |
| <img src="images/VegetationMeshSettings_icon.png" width="24" height="24" align="absmiddle"> [Vegetation Mesh Settings](components/VegetationMeshSettings.md) | Configure mesh refinement for vegetation regions. OutdoorPlus |

### Visualization
| Name | Description |
|---|---|
| <img src="images/ReadCells_icon.png" width="24" height="24" align="absmiddle"> [Read Cells](components/ReadCells.md) | Read cell connectivity and cell zones for a region. OutdoorPlus |
| <img src="images/FaceWarnings_icon.png" width="24" height="24" align="absmiddle"> [Face Warnings](components/FaceWarnings.md) | Visualize faces that fail tet decomposition during topoSet. OutdoorPlus |
| <img src="images/CreateOBJ_icon.png" width="24" height="24" align="absmiddle"> [Create OBJ](components/CreateOBJ.md) | Export an OBJ mesh from a polyMesh description. OutdoorPlus |
| <img src="images/CreateMesh_icon.png" width="24" height="24" align="absmiddle"> [Create Mesh](components/CreateMesh.md) | Create a visualization mesh from polyMesh point/face data. OutdoorPlus |
| <img src="images/ReadcheckMesh_icon.png" width="24" height="24" align="absmiddle"> [Read checkMesh](components/ReadcheckMesh.md) | Read and visualize sets produced by checkMesh. OutdoorPlus |

