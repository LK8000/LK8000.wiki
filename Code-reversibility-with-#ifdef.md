In LK8000 project some complicated and dangerous fixes or new features are required to be easily reversible with #ifdef C preprocessor commands.

To make the process easier [that GIST](https://gist.github.com/811864) was created. That scripts automatically creates #ifdef commands for all changes introduced between 2 GIT revisions.

Usage:

1. Implement new feature and commit it to GIT in one ore more revisions.
1. Determine revision identifiers for the code before and after your changes.
1. Run
`do_reverse.pl REV_BEFORE REV_AFTER CHANGE_LABEL`
1. Modified files will be automatically updated with #ifdef CHANGE_LABEL commands.
1. It is possible that the script will make line endings in updated files not consistent. Please verify that (and fix if needed) before final commit.

Example output:  
```c
#ifndef MAP_ZOOM
  if (AutoZoom && DisplayMode != dmCircling) {
#else /* MAP_ZOOM */
  if (zoom.AutoZoom() && !mode.Is(Mode::MODE_CIRCLING)) {
#endif /* MAP_ZOOM */
```

THE SCRIPT WILL CREATE MOST LIKELY ALMOST UNREADABLE CODE. IT IS GOOD ONLY FOR EMERGENCIES.

PLEASE IF POSSIBLE DO YOUR IFDEF for code reversibility manually, for a "human readable" code.
Use this code only if you could not do it manually, but expect the worst:
In case of very big changes, and unreadable code, commit will be REFUSED!!!
So please do always consider code reversibility as a necessary and not optional issue.
See examples of options.h . Those changes were made manually. 
For 2 years I have been using this manual approach, and I will have no mercy if someone will claim for the 
future that he could not do it manually as well for his first time: commit refused for sure!
Be warned. Think about reversibility. Not an optional. Paolo.


