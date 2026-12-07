# Escape of the lightest mass in Burrau's Pythagorean orbit

The claim concerns exactly the initial state in the catalogue, with masses
3, 4 and 5 and the given positions at rest. The certified quantity is the
binary indicator in the verification contract.

The checker starts at the exact initial state and integrates the
collision-free Newtonian orbit in regularized Jacobi coordinates. A
Levi-Civita chart regularizes the closest pair. In a chart, write
r=q_j-q_i=(x^2-y^2,2xy), rho=x^2+y^2, let R be the remaining body's
position relative to the pair barycenter, and use the associated canonical
momenta. The regularized Hamiltonian is
Gamma=|w|^2/(8mu)-m_i*m_j+rho*(|P|^2/(2nu)-E+V), where mu and nu
are the reduced masses, E=-769/60, and V is the interaction of the third
body with the pair. Physical time satisfies dt/ds=rho. Adding the inverse
distances to the two external interactions gives a polynomial vector
field. Positive distance lower bounds on an entire integration tube
certify no collision. At every chart transition the same physical
endpoint is rigorously enclosed before the next tube begins.

All arithmetic is outward rounded on a dyadic grid. For a step h the
code first verifies strict inclusion X+[0,h]f(B) in the interior of B,
which establishes existence within the tube B by the first-exit
argument. Taylor coefficients are computed by polynomial substitution
at the start interval; the last coefficient is instead enclosed over
the entire tube to bound the remainder. Changing the Taylor order
or step size cannot waive these tests.

At a late state the code verifies a permanent-escape guard with exact
intervals. For the near guard let b be the heavier pair separation, d
the lighter body's distance to the pair barycenter, e=|r'|^2/2-9/b,
and L=r cross r'. Require d>=6, d'>=14/5, e<=-7 and |L|>=1/4.
Bootstrap b<=3/2 and d'>=3/2. The exterior relative acceleration has
norm at most 12/(d-b)^2. Integrating the radial inequality gives
d'^2 >= (14/5)^2-24/(9/2) > (3/2)^2. The tidal acceleration on the
relative vector r is at most 6b/(9/2+(3/2)s)^3, with s the elapsed
physical time. It follows that the binary energy gains less than 1,
while angular-momentum magnitude loses at most 2/9. Hence e<-6,
b<3/2 and |L|>0. Because e<0 implies b>L^2/18, the binary avoids
collision, and the same bounds keep the third mass away forever.
The code also accepts a far guard (d>=20, d'>=2, e<=-6 and |L|>=1/20);
bootstrapping b<=2 and d'>=1 gives radial speed loss at most 12/18,
energy gain at most 1/18 and angular-momentum loss at most 1/27.
In either case all separations stay positive and d grows without bound.

The transport uses a 420-bit dyadic grid and the derivatives for the
Taylor remainder use a separate 85-bit dyadic grid. The step tube is
enclosed outward when converted to the latter grid, and the remainder
enclosure is converted back exactly. In a complete local Python 3.12
replay from the exact initial state this version accepted 10,642 steps
over 26 chart changes, passed the escape guard near t=61.013, and printed
the exact claim [1,1]. The qualitative outcome was previously found
numerically by Szebehely and Peters (1967, Astronomical Journal 72, 876);
the claim here is a rigorous enclosure for the catalogue's particular
initial state, not a new qualitative prediction or a general solution
of the three-body problem.
