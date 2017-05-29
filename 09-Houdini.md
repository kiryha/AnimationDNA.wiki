# Integrate Houdini with Animation DNA
|  [Folders](#folder-structure)  | [Environment](#environment-setup)  |
### Folder structure
Houdini project root folder `<rootProject>/PROD/3D`, same as Maya project root.  
Root for hip: `<rootProject>/PROD/3D/scenes/FX`  
Cashes: `<rootProject>/PROD/3D/cache`. ABC - alembic, GEO - bgeo, VDB - volumes.  
Houdini assets: `<rootProject>/PROD/3D/hda`  
Textures:  `<rootProject>/PROD/3D/sourceimages`  
Further folder division should replicate [Maya structuring](02-Codex-DNA#structuring) consistently. 

## Environment setup
`$JOB` - root for Houdini project.  
`$HIP` - path where Houdini scene is.  
`HOME` - Houdini settings for user

# Houdini quick tips:  
[Hotkeys 16](#hotkeysp)  | [ATTR](#attributes-and-parameters) | [Dynamic](#dynamic) | [Rendering](#rendering) | [Expressions](#expressions) |  [VEX](#vex) | [Glossary](#glossary)

## Hotkeys
### Network view
- **Align** nodes: press `A`, press LMB, move left(or up)  
- **Move** node with **upstream** connections: `Shift` + `LMB` + move  
- **Move** node with **downstream** connections: `Ctrl` + `LMB` + move
- **Duplicate** node: `Alt` + `LMB` + move . 
- **Duplicate** node with **upstream** connections: `Alt` + `Shift` + `LMB` + move  
- **Duplicate** node with **downstream** connections: `Alt` + `Ctrl` + `LMB` + move  
- Set **display and render** flag: `R` + `LMB` click   
- Set **render** flag: `T` + `LMB` click   
- Set **bypass** flag: `Q` + `LMB` click  
- Set **template** flag: `W` + `LMB` click  
- **Reoder** inputs: `Shift` + `R`  
- Add **dot**: `Alt` + `LMB` click . 
- **Pin** the wire: `Alt` + `LMB` click  
- **Cut** the wire: `Y` + `LMB` drag  
- **Set** quickmark 1: `Ctr` + `1`  
- **Go to** quickmark 1: `1`  
- **Togle** quickmarks: tilda

## Attributes and parameters
[Attributes](http://www.sidefx.com/docs/houdini/model/attributes)  
[Global expression variables](http://www.sidefx.com/docs/houdini14.0/expressions/_globals)  
[Standard variables](http://www.sidefx.com/docs/houdini/nodes/sop/standardvariables)  
[Local SOP variables](http://www.sidefx.com/docs/houdini/nodes/sop/point#locals)

## Dynamic
### DOP Fluids
[Add source](#add-source) > [add DOP sim](#add-fluid-simulation) > [add output](#add-output)

#### Add source 
In OBJ root create source — **Geometry** node as an emitter for the fluid simulation:
- Create geometry
- Add **Fluid Source** and **Null** (OUT_EMMITER) nodes at the end of the flow.  
- **Fluid Source**: Scalar Volume > SDF From Geo > Out Feather Length > decrease for less blur

#### Add fluid simulation
  
In OBJ root create **DOP Network** node, dive in.  
Create **Pyro Solver**, **Smoke Object** (fluid container), **Resize Container**, **Source Volume** (import SOP volume data). Connect:  
- **Smoke Object** >> **Pyro Solver** `[1]`
- **Resize Container** >> **Pyro Solver** `[2]`
- **Source Volume** >> **Pyro Solver** `[5]`

Create microsolver (e.g. **Gas Turbulence**), connect to **Pyro Solver** `[3]`  (combine them with **Merge** if more than one)  
Create forces, put them after **Pyro Solver**

Alternative import source: in **Smoke Object** > Initial Data > `*` SOP Path  
Alternative resize:  
- create **Gas Resize Fluid Dynamic** microsolver,  
- connect to **Pyro Solver** `[2]`,  
- Set Bounds > Tracking Object (create **Bound** node after geometry nodes in simulatuion source, set Upper and Lower bounds, e.g.`0.1` ),  
- Set Padding: the lover number — the higher simulation speed

**Gas Disturbance** — small size noise, combine 3 solvers with `[0.3] [0.1] [0.03]` values.  
**Gas Turbulence** — big size noise.  
**Gas Dissipate** — fading of fluid  
**Gas Vortex Confinement** — keeps and increase swirling parts of simulation
  
Modify nodes parameters in **DOP Network** node:
- **Source volume**:
  - initialize > switch Source Fluid and back to Source Smoke
  - Volume Path > set path to source (OUT_EMMITER)
  - Masks > Velocity Volumes > set to `density`, to limit vel field from source
- **Smoke Object**: Division > decrease for higher resolution  
- **Resize Container**: Padding > decrease to be faster

#### Add output
In OBJ root create output – **Geometry** node to write/read cache and use for rendering or export:
- Create **Geometry** node, dive in.
- Add DOP I/O node, set:
  - Set Geometry File
  - DOP Network — DOP sim node
  - DOP Node — Smoke node
  - Fields – eg. density, vel, etc

## Rendering
### OUT context
In OUT Context create Mantra Node
In Mantra:
- Candidate objects: del `*` to render nothing
- Objects > Force Objects: set name of Node to render

### SHOP context

## Expressions
Random scale: fit01(src value, result min, result max): `fit01(rand($PT), 1, 10)`

## VEX
##### Multiply distribution (make small smaller, big bigger):
```c
value = pow(value, 8.0);
```

##### Create geometry from points array:
```c
float searchRadius = ch('searchRadius');
int nearpnts[] = nearpoints(0, @P, searchRadius);
foreach (int pnt;  nearpnts){
    if(pnt != @ptnum){
        int line = addprim(0, 'polyline');
        addvertex(0, line, @ptnum);
        addvertex(0, line, pnt );
        }
    } 
```
## Glossary
Advection — movement of fields (e.g dencity or tempreture) along velocity vectors