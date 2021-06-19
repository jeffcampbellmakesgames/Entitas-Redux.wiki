## Overview

If custom code-generation functionality is needed for a project containing Entitas-Redux, this can be done by creating a Genesis Plugin. See instructions [here](https://github.com/jeffcampbellmakesgames/Genesis/wiki/Writing-Plugins) on writing Genesis Plugins along with a Hello World tutorial [here](https://github.com/jeffcampbellmakesgames/Genesis/wiki/Hello-World-Plugin).

In addition, there are Nuget packages available specific to Entitas-Redux:
* `EntitasRedux.Core` => Contains the Entitas-Redux runtime code.
* `EntitasRedux.Core.Plugins` => Contains the custom code-generation types used by Entitas-Redux Genesis Plugins. This can be used to extend code-generation for Entitas-Redux using the same data collected for the normal framework generation.

See this tutorial [[here|Hello World Entitas Redux Plugin]] for practical instructions on creating custom plugins.
