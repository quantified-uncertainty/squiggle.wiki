We have a new Interpreter being added to Squiggle, now called the "Reducer". 

Doing a solid job both integrating it into our current codebase, and then making things stable, will be a lot of work. 

## Immediate Next Steps
From Quinn, at: https://github.com/QURIresearch/squiggle/pull/68#issuecomment-1079391525
- We are tabooing formatting discussion at this time. Please message me if the inconsistencies are too much to bare and we'll reprioritize getting lint built out
- [ ] Renaming Extension to Interface
- [ ] Renaming CodeTree to Expression
- [ ] making the file that I'll be editing during [New interpreter with Reducer and Ozzie's interface](https://github.com/QURIresearch/squiggle/issues/100) at the top level, so that anything in any subdirectory at all is a black box from the perspective of the rest of squiggle-lang.

## Future Reducer Features
- [ ] function definition
- [ ] variable definition
- [ ] variable scope block
- [ ] single-line comments "#"
- [ ] CodeTreeValue should have a ``distribution`` type
- [ ] logging
- [ ] if then else
- [ ] accept outside environments (see [PR #53](https://github.com/QURIresearch/squiggle/pull/53))
- [ ] simple support for look-ahead, for mathematical optimizations
- [ ] store information on code trails, for debugging

## Future Reducer Cleanup
- [ ] Better documentation
- [ ] See if we might be able to get compartmentalization of functionality around ``CodeTree``, ``Extension`` and ``MathJs``
- [ ] Use at least 1-3 Rescript Interface files (assuming this is found to still make sense)