# Example

After building the package:

`roslaunch mujoco_contact_surfaces test_contact_surfaces.launch`

This launches a simple example of a soft box on top of a rigid box.

The loaded scene can be changed with this command:

`roslaunch mujoco_contact_surfaces test_contact_surfaces.launch modelfile:=<path to file>`

There are several example scenes in the [assets folder](https://github.com/ubi-agni/mujoco_contact_surfaces/tree/noetic-devel/mujoco_contact_surfaces/assets).

# Rosparams

To include the plugin one has to add it to the MujocoPlugins rosparam:

``` 
MujocoPlugins:
   - type: mujoco_contact_surfaces/MujocoContactSurfacesPlugin 
```

# XML custom parameters

To configure the contact surfaces mujoco xml custom parameters are used.

For example these custom parameters are used in the [box_on_box example](https://github.com/ubi-agni/mujoco_contact_surfaces/blob/53085a7f396664d689cd4e1bcb0a0048311f0130/mujoco_contact_surfaces/assets/box_on_box_world.xml#L20-L29):
```
<custom>
  <!-- All custom parameters related to contact surfaces have the prefix cs:: -->
  <text name="cs::HydroelasticContactRepresentation" data="kPolygon"/>
  <numeric name="cs::VisualizeSurfaces" data="1"/>
  <!-- If cs::ApplyContactSurfaceForces is 0 Contact Surfaces are only computed for tactile sensors and standard mujoco contacts are used to compute physics -->
    <numeric name="cs::ApplyContactSurfaceForces" data="1"/>
  <!-- Contact properties for each geom: hydroelasticModulus, dissipation, resolutionHint, staticFriction, dynamicFriction.
  A rigid object has hydroelasticModulus of 0 and dissipation of 1. 
  A soft box with a resolution hint of 0 uses a resolution automatically computed by drake. -->
  <numeric name="cs::box1" data="0 1.0 0.1 0.3 0.3"/>
  <numeric name="cs::box0" data="5e4 5.0 0 0.3 0.3"/>
</custom>
```
For more information about these parameters see the table below. The contact parameters of each geom are similar to the contact parameters used in drake. For more information about them please refer to the [Hydroelastic Contact User Guide](https://drake.mit.edu/doxygen_cxx/group__hydroelastic__user__guide.html) provided by drake.

| Parameter | Description |
|-----------|-------------|
| `cs::HydroelasticContactRepresentation` | The type of mesh used to compute the contact surfaces. Available options are `kPolygon` and `kTriangle`. |
| `cs::VisualizeSurfaces` | If set to 1 the constact surface mesh will be visualized. Red areas in the mesh indicate high pressure; blue areas indicate low pressure. |
| `cs::ApplyContactSurfaceForces` | If set to 0 contact surfaces are only used for tactile sensors. Standard mujoco contacts are used to compute physics. |
| `cs::<geomName>` | Every geom that sho
uld be considered for hydroelastic contact should be listed here. The given numeric values represent contact properties for this geom: hydroelasticModulus, dissipation, resolutionHint, staticFriction, dynamicFriction.  A rigid object has hydroelasticModulus of 0 and dissipation of 1. A soft box with a resolution hint of 0 uses a resolution automatically computed by drake. |