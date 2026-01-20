<!-- 
DONE -Finish hardware packaging for the spine and displays

DONE - Fill premade variables to create startup sequence

Create Config app
 needed config options:
 - Reset to default
 - Change each of the 3 layers' hue
 - Full Restart

Start work on NavBall(tm) app. Need to either use Vega's waypoint handling or come up with a better one and create a waypoint handling app/function of the nav ball.
 - needed variables:
    +/O for compass WP (possibly another set for 2nd WP)
    x/y/z for axis (possibly +z/-z/+x/-x/+y/-y)
    / | \ - for displaying sphere latitudinal and longitudinal lines OR 2 characters to show top/bottom
    Mimimum 7, maximum 14 characters

Repackaging hardware into crates for alternate installation
 - design socket for connecting local spine network between crates (using main crate connection to connect to general ship network)
 - see if display driver hardware can fit within a single crate or the crate will need to be cut
 - Figure out connection between scheme for physical app connection ports as well as general design for apps to be shoved into crates

Start work on combat hardened version with armored crates.
 - Test if apps/display drivers can be have duplicates running at the same time with no issues.
 - potentially test if variables can be longer/more obscure to prevent variable conflicts so that spine can run on main ship network instead of isolated. This will increase reliability



 -->