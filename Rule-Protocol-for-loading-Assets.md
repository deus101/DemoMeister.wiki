When launching Deploy(should be called something else, deploy is the editing build of the engine)

We are insured that the executable is fed a config files with a path to the Projectfolder and the name of the Production.

Which will be a folder inside the Productions folder, which contains the initial source/header files which inherits from the DemoMeister class.
And the Folder called "ProductionVault"

Next to the production folder is the Assets folder (should be called GlobalVault).

In the "Assets" folder currently there is:

1. *GlobalMapVault
2. *GlobalMaterialVault
3. GlobalModelVault
    * Divided into poly and SDF at the moment.
    * Poly folders with will include any mtl and maps native to the model)
4. GlobalShaderVault
   *. the purpose are in the names,as it is now there are the Deferred folder 
   *. which are divided into Geometry Light first and foremost 
   *. second name after underscore is meant to denote the "assembly" like Mesh or Raymarching, Dir or Pointlight)

5. PipeLineRepo.
   * You could call these the base master definition of the passes.  You need a RenderPackets and A Buffer and a specific  buffer procedure.
   * One Buffer Procedure can be included in several "PassItemnator" with packets suited to the stage its selected to.
   * I plan to use these as the basis in creating render queues procedures at runtime.