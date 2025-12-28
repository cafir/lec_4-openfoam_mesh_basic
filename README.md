# lec_4-openfoam_mesh_basic

OpenFOAM Mesh Basic

Mesh Terminology
In CFD Simulation a fluid domain is taken to solve the fluid behavior inside it using numeric.
Its mean the continuous domain is break into smaller sub-domain that called discretization.
This sub-domain are known as the Cells, where the boundary condition take places.

Cell: control volume created by domain discretization
Node: grid point (when the every cells connected)
Cell center: center of a cell
Edge: boundary of a face
Face: boundary of a cell 
    - Internal
    - Boundary
Zone/domain: grouping of nodes, faces, cells.
Node positions realtiove to the vertices
    - cell centered
    - cell vertex
    - staggered

Mesh Type

Structured Grids
the neighborhood of cells is next to each other.
- Cartesian
  on cartessian mesh all line are crossing each other at 90 degrees angle.
  on x direction i+1 or i-1
  on y direction j+1 or j-1
  - Grid lines are always parallel to the coordinate axes.
  - Orthogonality: all grid lines cross at 90 degree.
-Curvilinear
  - Coordinate surfaces are curved to fit boundaries (The mesh are fitting the surface)
 
Block-structured Grids
- Matching
  The grid on the common boundaries between the regions is the same
- Non-matching
- Chimera (overset)

Unstructured Grid
- Triangular grids (tetrahedral)
  - Robust meshing algorithms
- Quadrilateral (hexahedral)
  - Best for CFD calculations
- Polygon (polyhedral)
  - similar to tet, with less computational overhead
- Hybrid

Quad/Hex advantages vs Tri/Tet
- Higher quality solutions for flow-aligned problems.
- Fewer cells/nodes than a comparable tri/tet mesh.
- Reduced numerical diffusion.

Mesh in OpenFOAM
Unstructed mesh design
- capable of handling structured

Basic mesh generation
- blockMesh
- Block structured meshes
- Curved internal and external boundaries
- the mesh is setup in a script (no GUI)
- good for simple geometries

Advanced mesh generation
- snappyHexMesh, cfMesh
- automatic mesh generator for complex geometries
- possibility of mesh refinement at desired regions
- parallel

Mesh import
- gambitToFoam, ansysToFoam, cfxToFoam
