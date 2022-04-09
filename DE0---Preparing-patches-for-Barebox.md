To prepare patches for Barebox (barebox and barebox-aux packages), I had to make the appropriate defconfig:

    make terasic_de0nano_cyclone5_defconfig

Then I forced downloading, unpacking and configuring the barebox and barebox-aux:

    make barebox-configure barebox-aux-configure

Then in `output/build/barebox-2021.07.0` and `output/build/barebox-aux-2021.07.0` I run `git init`.
Afterwards, I added the files, that I had to modify (in the appropriate directory): 

    git add pinmux_config.c
    git commit -a -m original

Later, I edited the file as required, and finally generated the file:

    git diff > /tmp/name_of_the_pach.patch

Of course I have named the patches according to their meaning. Finally I have copied the patches to the right directories:
`boot/barebox/barebox` and `boot/barebox/barebox-aux`.
