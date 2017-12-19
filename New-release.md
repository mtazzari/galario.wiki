## Source code

Once all changes in `master` pass all tests on travis and on GPU.

Set the package version at the top of `CMakeLists.txt`

    set(PACKAGE_VERSION 1.02)

and commit to master. 

## testing and docs

Wait until travis tests pass and the new docs are deployed.This is signaled by a slack message if the docs changed.
Look at test output at https://travis-ci.org/mtazzari/galario/ Are there warnings to take care of?

Check that the docs at https://mtazzari.github.io/galario/ look ok. 

## Github

1. Create a tag by creating a new release with notes on the web.
1. Download the tar ball

## Conda 

Our feedstock is at https://github.com/conda-forge/galario-feedstock

Clone it, then edit `galario-feedstock/recipe/meta.yaml`