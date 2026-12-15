# Experimental limiter SOL mesh

Set `limiter_sol_grid=.true.` and `xpoint=.false.` in `&in1`. Set
`n_boundary`, `R_boundary` and `Z_boundary` to the ordered first-wall contour.
The source equilibrium grid must cover the full contour and its flux must
vary monotonically from the magnetic axis to the wall along each ray.
The contour must be star-shaped about the magnetic axis. For a rectangular
source mesh, set its bounds so that it contains the whole wall. The boundary
arrays still have their usual meaning during the initial equilibrium setup.
Supply equilibrium boundary flux data where that setup requires it.

`n_flux` sets the number of radial rows up to the sampled limiter flux,
`n_open` adds rows out to the wall, and `n_tht` sets the poloidal resolution.
The minimum values are 2, 2 and 8, respectively. The mesh follows flux
contours away from the wall and smoothly departs from flux alignment as
rows approach the wall. The last row places nodes on the input polygon.
JOREK's curved element edges interpolate between those nodes.
