To avoid having to remember to update the `README.md` file with every version bump of every component, I've created a small script called `update_readme.sh` which runs an ansible playbook against the local machine. 

To edit the `README.md` file, update the `README.j2` jinja2 template instead, then run `update_readme.sh`. 

To bump versions of dependencies (which happens often for ffmpeg), just update `common.yml` then run `update_readme.sh`. 