
{% set ACCESS_MODEL = "ACCESS-OM3" %}
{% set ACCESS_PACKAGE = "MOM6" %}
{% set ACCESS_MODEL_URL = "https://github.com/ACCESS-NRI/ACCESS-OM3" %}
{% set use_spack = "/getting_started/spack" %}
[ACCESS models]: /models
[model config]: models/access_models/access-om/#access-om3
[model component]: /models/model_components/ocean/#mom6
[gadi]: https://opus.nci.org.au/display/Help/0.+Welcome+to+Gadi#id-0.WelcometoGadi-Overview
[spack-configuration-scopes-documentation]: https://spack.readthedocs.io/en/latest/configuration.html#configuration-scopes

!!! warning
    This step is *not* required if you *only* want to run an ACCESS released model configuration. If you are looking for information on how to run a model, refer to the [Run a Model](/models/run_a_model) section.

# Gadi-Terminal Build Workflow

The instructions below cover the _Spack develop_ workflow, designed for iterative model development, where you repeatedly modify the source code, recompile, and test the model. They demonstrate how to modify the [model component] for [ACCESS-OM3][model config] and re-compile the relevant {{ACCESS_MODEL}} dependencies on [NCI](https://nci.org.au/about-us/who-we-are)'s supercomputer [_Gadi_][gadi] using the [Spack](https://spack.readthedocs.io) software manager.

## About

The following instructions outline how to build an ACCESS model and its dependencies, using the build-from-source package manager [Spack](https://spack.readthedocs.io).<br>

These instructions may suit more advanced users who are making iterative changes and need to repeatedly modify the source code, recompile it and run tests. This option also requires setting up a Spack build environment.<br>
If you want to modify and build a model, while maintaining a clear record of your changes and being able to share the modified builds with others, refer to [GitHub Build Workflow](/models/develop_a_model/github_build_workflow) instead.

The build workflow described in this page is specifically designed to run on [NCI](https://nci.org.au/about-us/who-we-are)'s supercomputer [_Gadi_][gadi].

As an example, in the following instructions we will show how to modify [MOM5 component] for [ACCESS-ESM1.5][esm1.5 config] and re-compile the relevant ACCESS-ESM1.5 dependencies. All other components and packages (i.e., dependencies) of the official [ACCESS-ESM1.5 release]({{esm1_5_build_config}}) will remain unchanged.

!!! tip
    The following instructions are valid (with simple tweaks) for all [ACCESS models].

## Prerequisites

- **NCI Account**<br>
    These instructions are tailored specifically for _Gadi_. To use _Spack_ on _Gadi_, you need to [Set Up your NCI Account](/getting_started/set_up_nci_account).

- **Membership of the `vk83` project**<br>
    The shared _Spack_ instance is distributed through `/g/data/vk83`. Request membership through [my.nci.org.au](https://my.nci.org.au/mancini/project/vk83).

- **A project with writable `/g/data` and `/scratch` space**<br>
    _Spack_ installs your builds under `/g/data/$PROJECT/$USER/spack/` and stages source code under `/scratch/$PROJECT/$USER/`. Building a full model can consume a lot of storage, so check your quota with `lquota` before starting.

## Enable spack

To make _Spack_ available run:
```
module use /g/data/vk83/modules
module load spack
```

<terminal-window>
    <terminal-line data="input">module use /g/data/vk83/modules</terminal-line>
    <terminal-line data="input">module load spack</terminal-line>
    <terminal-line lineDelay=1000>Spack environment set up using /g/data/vk83/apps/spack-shared/1.1/spack/share/spack/setup-env.sh</terminal-line>
    <terminal-line lineDelay=0>Spack user cache set to /g/data/\$PROJECT/\$USER/spack/1.1/spack-user-cache</terminal-line>
</terminal-window>

## Choose the ACCESS model and model component to develop

We begin by choosing the ACCESS model we'd like to develop, for example, `ACCESS-OM3`:

```bash
git clone https://github.com/ACCESS-NRI/ACCESS-OM3.git
cd ACCESS-OM3
spack env activate -p .
```

<terminal-window>
    <terminal-line data="input">git clone https://github.com/ACCESS-NRI/ACCESS-OM3.git</terminal-line>
    <terminal-line>Cloning into 'ACCESS-OM3'...</terminal-line>
    <terminal-line>remote: Enumerating objects: 2161, done.</terminal-line>
    <terminal-line>remote: Counting objects: 100% (1086/1086), done.</terminal-line>
    <terminal-line>remote: Compressing objects: 100% (332/332), done.</terminal-line>
    <terminal-line>remote: Total 2161 (delta 963), reused 767 (delta 753), pack-reused 1075 (from 1)</terminal-line>
    <terminal-line>Receiving objects: 100% (2161/2161), 537.50 KiB | 4.13 MiB/s, done.</terminal-line>
    <terminal-line>Resolving deltas: 100% (1483/1483), done.</terminal-line>
    <terminal-line data="input">cd ACCESS-OM3</terminal-line>
    <terminal-line data="input" directory="~/ACCESS-OM3">spack env activate -p .</terminal-line>
    <terminal-line>remote: Enumerating objects: 3205, done.</terminal-line>
    <terminal-line>remote: Counting objects: 100% (3205/3205), done.</terminal-line>
    <terminal-line>remote: Compressing objects: 100% (1347/1347), done.</terminal-line>
    <terminal-line>remote: Total 3205 (delta 1480), reused 2635 (delta 1038), pack-reused 0 (from 0)</terminal-line>
    <terminal-line>Note: switching to '2026.09.005'.</terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>You are in 'detached HEAD' state. You can look around, make experimental</terminal-line>
    <terminal-line lineDelay=0>changes and commit them, and you can discard any commits you make in this</terminal-line>
    <terminal-line lineDelay=0>state without impacting any branches by switching back to a branch.</terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>If you want to create a new branch to retain commits you create, you may</terminal-line>
    <terminal-line lineDelay=0>do so (now or later) by using -c with the switch command. Example:</terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>git switch -c <new-branch-name></terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>Or undo this operation with:</terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>git switch -</terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>Turn off this advice by setting config variable advice.detachedHead to false</terminal-line>
    <terminal-line lineDelay=0></terminal-line>
    <terminal-line lineDelay=0>HEAD is now at b6fc4a4 ACCESS-OM3 versions for next release (#500)</terminal-line>
    <terminal-line data="input" directory="[ACCESS-OM3] ~/ACCESS-OM3"></terminal-line>
</terminal-window>

The `spack.yaml` file inside the `ACCESS-OM3` directory specifies the component packages and their versions that constitute the coupled model. By inspecting the `spack.yaml` you can identify the correct Spack package name of a component package. For example, `access-mom6` is the Spack package name of MOM6.

Next, in the `spack.yaml`, identify the version of the component Spack package that you want to develop. The version is prefixed by `@`. The snippet below is from the `ACCESS-OM3` component `access-mom6`, where the version is `2026.05.003`:
```
spack:
...
  packages:
...
    access-mom6:
      require:
      - '@2026.05.003'
      - +mom6_solo
      - fflags="-march=sapphirerapids -mtune=sapphirerapids -unroll"
      - cflags="-march=sapphirerapids -mtune=sapphirerapids -unroll"
```

## Spack develop the package

When you develop a package within a Spack environment, Spack needs to know that the desired package is "in development", and be able to access its source code. This is done through the `spack develop` command with the previously identified Spack package name and version:

```
spack develop access-mom6@2026.05.003
```

<terminal-window>
    <terminal-line data="input" directory="[ACCESS-OM3] ~/ACCESS-OM3">spack develop access-mom6@2026.05.003</terminal-line>
    <terminal-line><span class="spack-indigo">==></span> Cloning source code for access-mom6@=2026.05.003</terminal-line>
    <terminal-line data="input" directory="[ACCESS-OM3] ~/ACCESS-OM3"></terminal-line>
</terminal-window>

This clones the MOM6 repository at the Git commit reference that maps to the Spack version `2026.05.003` into the directory `access-mom6`. Then, it inserts the following new section in the `spack.yaml`:
```
spack:
...
  develop:
    access-mom6:
      spec: access-mom6@=2026.05.003
```
This section tells Spack that it should build from the local clone of MOM6, rather than fetching from GitHub. As a consequence, any code modification to test should be made in the local clone directory.

## Build the model

The next step of the process is called concretization. It determines the precise details of all the dependencies that are needed to build the model:

```
spack concretize -f
```

!!! tip
    Estimated time to complete: 1-10 minutes

<terminal-window>
    <terminal-line data="input" directory="[ACCESS-OM3] ~/ACCESS-OM3">spack concretize -f</terminal-line>
    <terminal-line lineDelay=2000>
        <span class="spack-indigo bold">\==></span> Concretized 1 spec:
    </terminal-line>
    <terminal-line>
        <span class="spack-grey keep-blanks"> -   so4gprs </span>
        <span>access-om3</span><span class="spack-cyan">@latest</span>
        <span class="spack-indigo">build_system=bundle</span>
        <span class="spack-pink">platform=linux os=rocky8 target=x86_64_v4</span>
    </terminal-line>
    <terminal-line>
        <span class="spack-grey keep-blanks"> -   eogf43h </span>
        <span class="keep-blanks">    ^access-3</span><span class="spack-cyan">@2026.03.002</span>
        <span class="spack-green">cflags='-march=sapphirerapids -mtune=sapphirerapids -unroll' fflags='-march=sapphirerapids -mtune=sapphirerapids -unroll'</span>
        <span class="spack-indigo">/~ipo build_system=cmake build_type=Release commit=5eaac41f7cd4ea5f6a2aa9c5639da9a490f309ce configurations:=MOM6,MOM6-CICE6,MOM6-CICE6-WW3 generator=make</span>
        <span class="spack-pink">platform=linux os=rocky8 target=x86_64_v4</span>
        <span class="spack-green">%c,fortran=oneapi@2025.2.0</span>
    </terminal-line>
    <terminal-line>...</terminal-line>
    <terminal-line>...</terminal-line>
    <terminal-line>... Output truncated for brevity ...</terminal-line>
    <terminal-line>
        <span class="spack-indigo bold">\==></span> Updating view at /$HOME/ACCESS-OM3/.spack-env/view
    </terminal-line>
</terminal-window>

This must be repeated every time the `spack.yaml` is modified.

Now the model is ready to be compiled and installed, including any local source code modifications in the `access-mom6` sub-directory:

```
spack install
```

!!! tip
    Estimated time to complete: 1-45+ minutes.

<terminal-window>
    <terminal-line data="input" directory="[ACCESS-OM3] ~/ACCESS-OM3">spack install</terminal-line>
    <terminal-line>
        <span class="spack-green">[+]</span>
        /usr (external glibc-2.28-vuczjrbyzfif5nzgt5gqbrdrzaioihy6)
    </terminal-line>
    <terminal-line>
        <span class="spack-green">[+]</span>
        /g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/compiler-wrapper-1.1.0-4vm57ydwr3x5uq2jhwsv7ltk6az3hxxs
    </terminal-line>
    <terminal-line>
        <span class="spack-indigo bold">\==></span>
        intel-oneapi-compilers@2025.2.0 : has external module in ['intel-compiler-llvm/2025.2.0']
    </terminal-line>
    <terminal-line>...</terminal-line>
    <terminal-line>
        <span class="spack-indigo bold">\==></span>
        <span class="bold">Installing</span>
        <span class="spack-green">python-venv-1.0-qlaqm76cempvsddzqvebwz6ye52iebfn</span>
        <span class="bold">[7/43]</span>
    </terminal-line>
    <terminal-line>...</terminal-line>
    <terminal-line>
        <span class="spack-indigo bold">\==></span>
        <span class="bold">Installing</span>
        <span class="spack-green">py-setuptools-82.0.1-4gcy3ox37n3fv57iafegbxy6xgtrvp2i</span>
        <span class="bold">[21/43]</span>
    </terminal-line>
    <terminal-line>...</terminal-line>
    <terminal-line>...</terminal-line>
    <terminal-line>... Output truncated for brevity ...</terminal-line>
    <terminal-line>
        <span class="spack-indigo bold">\==></span> Updating view at /$HOME/ACCESS-OM3/.spack-env/view
    </terminal-line>
</terminal-window>

The modification of source code followed by `spack install` can be done iteratively.

## Use the generated executable

To use the generated executable, use *Spack* to find the full path to the new executable:

```bash
spack location -i access3
```

Take the displayed path, with `/bin/` appended, and then prepend it to the existing `exe:` entry in the *payu* `config.yaml`. When running *payu*, add `-r false` to the run command to turn off manifest checking, as the executable has changed.

!!! tip
    In this case, we located `access3` because that is the {{ACCESS_MODEL}} dependency that builds the executables. The specific dependecy that builds the model executable varies for each specific model. If you are unsure which dependency to locate to find the executables for your model, consider asking a question on the [Hive Forum](https://forum.access-hive.org.au/).

## Troubleshooting build errors

Sometimes you might encounter errors while compiling the packages. _Spack_ prints out the error message and generates a full build log that can be viewed by the user. The location of the build log is shown at the end of the error message.

??? code "Click to see the error log example"
    ```
    $ spack install
    ...
    ==> No binary for access-mom6-stable-7p2x5g7p72kjliot4rnvqaxk7eh2mpda found: installing from source
    ==> Installing access-mom6-stable-7p2x5g7p72kjliot4rnvqaxk7eh2mpda [35/39]
    ==> No patches needed for access-mom6
    ==> access-mom6: Executing phase: 'cmake'
    ==> Error: ProcessError: Command exited with status 1:
        '/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/cmake-3.31.11-4xpsc6gicgmaz3onofzohjaau76odzd3/bin/cmake' '-G' 'Unix Makefiles' '-DCMAKE_INSTALL_PREFIX:STRING=/g/data/tm70/$USER/spack/1.1/release/linux-x86_64_v4/access-mom6-stable-7p2x5g7p72kjliot4rnvqaxk7eh2mpda' '-DCMAKE_INSTALL_RPATH_USE_LINK_PATH:BOOL=ON' '-DCMAKE_INSTALL_RPATH:STRING=/g/data/tm70/$USER/spack/1.1/release/linux-x86_64_v4/access-mom6-stable-7p2x5g7p72kjliot4rnvqaxk7eh2mpda/lib;/g/data/tm70/$USER/spack/1.1/release/linux-x86_64_v4/access-mom6-stable-7p2x5g7p72kjliot4rnvqaxk7eh2mpda/lib64' '-DCMAKE_PREFIX_PATH:STRING=/g/data/tm70/$USER/spack/1.1/release/linux-x86_64_v4/access-generic-tracers-2026.09.000-2y3j5xtacj46gevx23vm6pmdd2uavhhz;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/access3-share-2026.03.002-m65pkhfhdcfromtvp3z5pwkejlcq6pp4;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/cmake-3.31.11-4xpsc6gicgmaz3onofzohjaau76odzd3;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/compiler-wrapper-1.1.0-4vm57ydwr3x5uq2jhwsv7ltk6az3hxxs;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/gmake-4.4.1-3sr5xy6gpvmfkr4ecptiqtbmcrqnczuk;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/access-mocsy-2025.07.002-5awgzcl5rbvkk4ei62uyk66hsp3avkr7;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/fms-2025.03-zw6tzbdvqmqkrkizhqisi3kvstrc2vjm;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/esmf-8.9.1-u56mitgtfbi2qlj3x7lw7ofxj7lw4b2l;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/fortranxml-4.1.2-l2i2droyqjjgnrsb6ort3no7hz5cpvnk;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/parallelio-2.6.8-a5un5qjas4eju5dpyhobdph5lwqgx4mv;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/netcdf-fortran-4.6.2-yze65gmryo5aren72ydkw742yerv2ag6;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/netcdf-c-4.9.3-i2yg6wiht4vl5slywg25qpd3avh6mh2y;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/bzip2-1.0.8-5umnxzum3fjmzr56pxz7rhpwx4hv6khk;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/c-blosc-1.21.6-ntor6vmuxx4jp7dejzypvuctslne5pw6;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/hdf5-1.14.6-ustivdivi5brfjuhd7wt525vxrd6rddw;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/libaec-1.1.4-patvd3yohb3sqh2m63t2e56o3q6p6hz3;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/lz4-1.10.0-pzf2vwga4yxnkxpp76uqzbzxxcpuslx4;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/snappy-1.2.1-qwtkwcddpmcko7vxptrwj7pavpijc6yo;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/zstd-1.5.7-fd6ey726t34uco4rkzrgcwoluryimrp7;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/zlib-ng-2.3.3-p2ctudzwaiqp6acuskgmu2h6kgvjfh6w;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/intel-oneapi-runtime-2025.2.0-hyun3ledkfevkt6ezyotlc45wzufscep;/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/gcc-runtime-15.1.0-r3jhjvxq3s4lt5fidxafye5utgjkvs6g;/apps/intel-tools/.packages/2025.2.0.575;/apps/openmpi/4.1.7' '-DCMAKE_BUILD_TYPE:STRING=Release' '-DCMAKE_VERBOSE_MAKEFILE:BOOL=ON' '-DCMAKE_INTERPROCEDURAL_OPTIMIZATION:BOOL=OFF' '-DCMAKE_POLICY_DEFAULT_CMP0090:STRING=NEW' '-DCMAKE_FIND_USE_PACKAGE_REGISTRY:BOOL=OFF' '-DCMAKE_EXPORT_COMPILE_COMMANDS:BOOL=ON' '-DMOM6_OPENMP:BOOL=OFF' '-DMOM6_ASYMMETRIC:BOOL=OFF' '-DMOM6_ACCESS3:BOOL=ON' '-DMOM6_SOLO:BOOL=ON' '' '' '/g/data/tm70/$USER/harshula/ACCESS-OM3/MOM6'

    2 errors found in build log:
        52    -- Found PIO: /g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/parallelio-2.6.8-a5un5qjas4eju5dpyhobdph5lwqgx4mv (Required is at least version "2.5.3") found components: C For
            tran
        53    -- FindPIO:
        54    --   - PIO_PREFIX [/g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/parallelio-2.6.8-a5un5qjas4eju5dpyhobdph5lwqgx4mv]
        55    --   - PIO Components Found: C;Fortran
        56    -- Found ESMF: /g/data/vk83/apps/spack/1.1/release/linux-x86_64_v4/esmf-8.9.1-u56mitgtfbi2qlj3x7lw7ofxj7lw4b2l/lib/libesmf.so (found suitable version "8.9.1", minimum required is
                "8.3.0")
        57    -- Configuring done (22.8s)
    >> 58    CMake Error at src/CMakeLists.txt:21 (target_sources):
        59      Cannot find source file:
        60
        61        equation_of_state/TEOS10/gsw_chem_potential_water_t_exact.f90
        62
        63      Tried extensions .c .C .c++ .cc .cpp .cxx .cu .mpp .m .M .mm .ixx .cppm
        64      .ccm .cxxm .c++m .h .hh .h++ .hm .hpp .hxx .in .txx .f .F .for .f77 .f90
        65      .f95 .f03 .hip .ispc
        66
        67
    >> 68    CMake Error at cmake/FortranLib.cmake:5 (add_library):
        69      No SOURCES given to target: mom6shared
        70    Call Stack (most recent call first):
        71      src/CMakeLists.txt:3 (add_fortran_target)
        72
        73
        74    CMake Generate step failed.  Build files cannot be regenerated correctly.

    See build log for details:
    /scratch/tm70/$USER/tmp/spack-stage/spack-stage-access-mom6-stable-7p2x5g7p72kjliot4rnvqaxk7eh2mpda/spack-build-out.txt

    ...
    ```

If the error is not obvious from the error message, see the build log for more information.

## Debugging a Model

For instructions on how to build a model with debugging options and run it through a debugger, refer to [Debug a Model](/models/develop_a_model/debug_a_model).

<custom-references>
- [https://spack.readthedocs.io/en/latest/](https://spack.readthedocs.io/en/latest/)
- [https://spack-tutorial.readthedocs.io/en/latest/tutorial_developer_workflows.html](https://spack-tutorial.readthedocs.io/en/latest/tutorial_developer_workflows.html)
</custom-references>
