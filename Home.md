EnderDragonControl.setCustomManager applies the custom PhaseManager which converts all calls of mojangs phase changes to use the phases which the developer can customize.

EnderDragonControl.getPhaseManager gives you some tools to set, and modify the phases of that specific ender dragon.

PhaseManager.getPhase returns an instance of a Phase EG: PhaseHoldingPattern which you can then cast to a IPhaseHoldingPattern and modified values, etc.

PhaseManager.getCurrentPhase returns an instance of an IPhase which you can again modify certain values depending on the type.

PhaseManager.setPhase expects an object that implements IDragonController AND IPhase. Example is shown in EnderDragonControl.

PhaseManager.createPhase converts a DragonControllerPhase(nms) class into an object(PhaseHoldingPattern, etc, can use this object to set values if you cast). Which can then be used in PhaseManager.setPhase.

PhaseList is the list of currently available phases for the EnderDragon. If you create custom phases you must call PhaseList.registerPhase providing the DragonControllerPhase object. See BasicPhaseList for examples.

PhaseList.getControllerPhase returns an instance of DragonControllerPhase based on the phase name. You would then use PhaseManager.createPhase, PhaseManager.setPhase to set it.



Also like to note anything that is an IPhase is also a IDragonController(nms). IPhase is just a way so your plugin can ignore version-specific imports while EnderDragonControl handles the data based on the versions supported and the version of the server. Anything not under the v1_12_R1, etc package should work on any version assuming the plugin handles that version.