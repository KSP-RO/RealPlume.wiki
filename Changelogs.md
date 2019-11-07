# RealPlume V13.1.0
- Move obsolete plumes to deprecated folder (has no impact on patches, they are not being removed, this is just to make it more obvious what is current).
- Upload new FX 
- 2 new kerolox sea level plumes to supersede all previous ones.
- 1 new kerolox vacuum plume to supersede all previous ones.

# RealPlume V13.0.1
- path fixes for Kerolox_lowerNk33
- change some start up sounds
- add emissionMult to cryogenic_upperBlue_ce
- add missing alphaMult and saturationMult to cryoengines derived plumes where relavant
- tweak shock cones on cryogenic_lowerRed_ce
- change running sounds for methalox plumes
- correct float curve errors

# RealPlume V13.0.0
New additions

- Update for KSP 1.8.x
- Kerolox NK33 plume (aimed at clusters like Tantares N1 1st stage)
- Hypergolic Vernier Red plume
- Upload new effects by me (Zorg, BY-NC-SA 4.0)
- New methalox lower shock plume (multi segmented plume with realistic shock diamonds)
- Add hypergolic lower orange shock plume (multi segmented plume with realistic shock diamonds)
- Hypergolic upper orange plume
- Hypergolic vernier orange plume
- Cryogenic orange vernier plume

Breaking change
- Replace methalox upper entirely with new FX. Any configs using Methalox_Upper need to be rewritten. (already done on realplume stock side)

Fixes
- Add decluster and emit on update to legacy hydrolox plumes
- Update expansion behaviour of hypergolic upper red and hypergolic upper yellow
- fix audio file patch in Cryogenic_upperBlue_CE
- boost volume for nuclear solid core plumes
- fix engage audio scaling for several prefabs
- Update cryogenic lower ablative plume 