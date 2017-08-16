# Welcome to the Escalator!

_I build this to rewrite Laravel controller dispatcher, so as to change namespace of route controller according to the version in header._

 - You just setting in the config file and build up your version controller, then it can work.
 - You are not have to care about the route file, and full version route is not necessary.
 - It can point to the nearest version although the given version is much greater. 

_You need set your controller namespace like:_ `App\Http\Controllers\User\v1_0;`