Here's a collection of custom bindings you can easily add to your [tigrc](http://jonas.nitro.dk/tig/tigrc.5.html).

* *Intent to add*: `bind status N !@git add -N %(file)` (might be useful if you want to add-patch a newly created file)
* *Stage a single line*: `bind stage 1 stage-update-line`
* *Interactive rebase*: `bind main B !git rebase -i %(commit)`
* *Revert*: `bind main ! !git revert %(commit)`