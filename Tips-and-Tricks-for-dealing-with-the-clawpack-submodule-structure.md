### Reset entire directory tree to a committed state:
     
    git checkout commit/branch/other_ref_spec
    git clean -xdf  # NOTE: this removes all untracked files and directories!
    git submodule update
    git submodule foreach git clean -xdf


