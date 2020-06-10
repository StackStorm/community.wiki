# Table Of Contents #

* [Overview](#Overview)
* [Preparation](#Preparation)
  - [Testing Before Starting Release](#Testing-Before-Starting-Release)
  - [Suggested "Order of Operations"](#Suggested-Order-of-Operations)
  - [Work off fresh st2ci and st2cd repos](#Work-off-fresh-st2ci-and-st2cd-repos)
* [Process for Major Release](#Process-for-Major-Release)
* [Process for Patch Release](#Process-for-Patch-Release)
* [Manual Testing for Web and Flow UI](#Manual-Testing-for-Web-and-Flow-UI)
* [Releasing st2web/bwc-ui](#Releasing-st2webbwc-ui)
  - [System Requirements](#System-Requirements)
  - [st2web](#st2web)
  - [bwc-ui](#bwc-ui)
* [Release known issues](#Release-known-issues)

---------------------------------------------------------------------------------

# Overview

## Before you start
Please get familiar with the [Useful Info for Release Managers](https://github.com/StackStorm/discussions/wiki/Useful-info-for-Release-Managers) and [Release Management Rotation](https://github.com/StackStorm/discussions/wiki/Release-Management-Rotation) process.

## Repositories ##

We have four different Packagecloud (RPM/Deb) package repositories:

| Environment |                              staging                             |                          production                       |
| ----------- | ---------------------------------------------------------------- | --------------------------------------------------------- |
| unstable    | [`1`](https://packagecloud.io/StackStorm/staging-unstable)       | [`2`](https://packagecloud.io/StackStorm/unstable)        |
| stable      | [`3`](https://packagecloud.io/StackStorm/staging-stable)         | [`4`](https://packagecloud.io/StackStorm/stable)          |

Code gets promoted through the following repositories:

1. [**StackStorm/staging-unstable**](https://packagecloud.io/StackStorm/staging-unstable) - the current state of `master`
2. [**StackStorm/unstable**](https://packagecloud.io/StackStorm/unstable) - latest `master` that passed end-to-end tests and promotion workflows at the scheduled daily time
3. [**StackStorm/staging-stable**](https://packagecloud.io/StackStorm/staging-stable) - current “release candidate”, aka the latest commit on a release branch (should only change while a release is actively taking place)
4. [**StackStorm/stable**](https://packagecloud.io/StackStorm/stable) - tagged releases, i.e. `3.0.0`, `3.1.0`, `3.1.1` - should only get updated when there is a release

Promotion of packages into staging-unstable and then into unstable is handled automatically by our pull request and nightly CI/CD workflows.

The release process carries the packages from unstable into staging-stable, and it is here where all of the testing and churn related to the new release is done. Release candidate testing is performed using the staging-stable repositories, and this is usually where the release workflow bugs are found. These bugfixes and workflow churn is usually related to the addition or removal of supported operating systems and (currently) Mistral support, but has also included Python 2 vs Python 3 issues and Node.js version issues in the past, and likely will in the future.

Once all of the release workflow churn is complete, and all release testing is done and passing, the staging packages are promoted to the stable repository.

The StackStorm release and promotion workflows do a lot of the heavy lifting for release managers.

# Preparation

## Testing Before Starting Release

Note that the below walkthrough calls out explicit testing at step 5. However, before starting the release process, it is highly encouraged that critical testing is performed on [StackStorm/unstable](https://packagecloud.io/stackstorm/unstable) packages first - that is, the latest changes to `master` branch that pass end-to-end testing.

Typically, the testing process highlights numerous bugs that need to be fixed, and if you've started this process, then those changes must be cherry-picked into the release branch. It's better instead to go through a "first wave" of this testing before going down this path, to make things easier on everyone. If done correctly, step 5, or testing after release branch has been cut, should be minimal.

While this does require `master` to be "frozen" for some time, which can be an inconvenience for the team, it can end up saving a lot of time in the long run because it will cut way down on cherry-picks into the release branch.

> Note also that packages are promoted to StackStorm/unstable on a schedule (20:00 server time, every day) so be sure to manually promote packages before each round of testing, and after each fix.

## Suggested "Order of Operations"

Based on the suggestions in the last section, here is the recommended order in which you perform release tasks:

1. MAKE A PLAN. Document all remaining issues to be fixed before proceeding, and manage the list down.
2. Assign and perform user acceptance testing of the current `unstable` packages
3. Start the release process below once you're confident that the current `master` could easily be a release candidate

## Work off fresh `st2ci` and `st2cd` repos

Make sure you do a fresh "git pull" for the `st2ci` and `st2cd` packs on the build node, and run `st2ctl reload --register-all` before starting any of this. It's important that each of these are working off the latest `master`, and that the running StackStorm instance has loaded all of these artifacts.

# Process for Major Release

**NOTE: PLEASE pay attention to each parameter in each command below. It's easy to just copy and paste these commands, but some of them refer to versions only relevant to previous releases. Before running any of these commands, please read each of the parameters and ensure it's accurate for the release you're running.**

0. Re-build the `st2cicd` server to make sure it's based on latest dev staging st2 version.
build_num should be latest CircleCI build number in `st2-packages` master (staging unstable).
    ```
    st2 run st2cicd.build-controller -a
    ```

The workflow will spin up a new `st2cicd` instance, provision & verify it, switch traffic to the new server and destroy the existing server, making sure that running workflows are not lost. Having the `st2cicd` server based on latest packages will help to identify some early bugs. 

Ideally, we want to do this more regularly than before release since we should be catching regression earlier. By the time we catch any regression here at this step in the release, this will completely throw a wrench in the release timeline.

1. Set the release version in the datastore so we can just copy and paste the commands below. Change the versions in the examples below accordingly. For the `NEXT` version, please make sure version is the next `${major}.${minor}` version you want on master. For example, if you are releasing 3.1.0 , the version value you want is 3.2.0. If you are releasing `THIS` version 3.2.0, the `NEXT` version should be 3.3.0. Note that even if you know there will be a follow-up patch release, you should still increment the minor version here. For instance if you are finishing 3.1.0 release and you know there will be a 3.1.1 release, you should still set `NEXT` version to `3.2.0`. The 3.1.1 release will be taken care of in the v3.1 branch.

    ```
    # Set the version for the PREVIOUS release
    st2 key set st2_prev_release "3.0.0"

    # Set the version for THIS release
    st2 key set st2_this_release "3.1.0"

    # Set the version for the NEXT release.
    st2 key set st2_next_release "3.2.0"
    ```

2. Release st2web modules and update bwc-ui, see [Releasing st2web/bwc-ui](#releasing-st2webbwc-ui)

3. Create release candidate for mistral
    ```
    st2 run st2cd.mistral_release_candidate version={{st2kv.system.st2_this_release}} -a
    ```

> Before running step 3, note that `master` of some of these repos may be protected. To allow stanley to push directly to master, `Include administrators` must be unchecked in branch protection settings: <br>
>![](https://i.imgur.com/sMrajx6.png)
> **Don't forget to revert the changes after finishing release**

4. Prepare the release branches for the st2 and bwc (st2 enterprise) repos. Once release branches are created, circleci jobs will be kicked off automatically to build the new packages for the release version. Login to circleci and wait for appropriate builds to complete. There should be a build on the release branch for each affected git repos. Rerun the circleci builds as necessary. Login to packagecloud to check for the new packages in staging-stable and staging-enterprise.
    
    ```
    st2 run st2cd.st2_prep_release version={{st2kv.system.st2_this_release}} -a
    st2 run st2cd.bwc_prep_release version={{st2kv.system.st2_this_release}} -a
    ```

> There is a known race issue between st2 and st2-packages. The workflow `st2cd.st2_prep_release` triggers circleci jobs for both repos which build and upload new st2 packages to packagecloud. One of the circleci jobs will fail. When the dust settles, delete the st2 packages from staging-stable and rerun the failed circleci job.

5. Use the following actions to test the packages for new install and upgrade from the last released version. For any more bug fixes during this step, the best practice is to commit to master and then cherry pick the fix to the release branch. When the fix is merged into the release branch, circleci should kick off builds for the affected repo automatically. Please remember to regression test the packages. Don't forget to provide the correct version (including patch) in the `version` parameter:
    ```
    #Community
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-staging-stable-u16 distro=UBUNTU16 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-staging-stable-u18 distro=UBUNTU18 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-staging-stable-el6 distro=RHEL6 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-staging-stable-el7 distro=RHEL7 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-staging-stable-el8 distro=RHEL8 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a


    #Upgrade Community
    st2 run st2ci.st2_pkg_upgrade_e2e_test hostname=st2-pkg-upgrade-staging-stable-u18 distro=UBUNTU18 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test hostname=st2-pkg-upgrade-staging-stable-u16 distro=UBUNTU16 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test hostname=st2-pkg-upgrade-staging-stable-el6 distro=RHEL6 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test hostname=st2-pkg-upgrade-staging-stable-el7 distro=RHEL7 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test hostname=st2-pkg-upgrade-staging-stable-el8 distro=RHEL8 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a

    #Basic Enterprise (tests only ldap backend installation, st2flow installation, ldap auth, and the same set of tests performed on the community version)
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-staging-stable-u18 distro=UBUNTU18 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-staging-stable-u16 distro=UBUNTU16 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-staging-stable-el8 distro=RHEL8 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-staging-stable-el7 distro=RHEL7 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-staging-stable-el6 distro=RHEL6 pkg_env=staging release=stable version={{st2kv.system.st2_this_release}} chatops=true -a

    #Upgrade Basic Enterprise
    st2 run st2ci.st2_pkg_upgrade_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-upgrade-staging-stable-u18 distro=UBUNTU18 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-upgrade-staging-stable-u16 distro=UBUNTU16 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-upgrade-staging-stable-el8 distro=RHEL8 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-upgrade-staging-stable-el7 distro=RHEL7 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    st2 run st2ci.st2_pkg_upgrade_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_stg_stable}}" hostname=st2-ent-pkg-upgrade-staging-stable-el6 distro=RHEL6 pkg_env=staging release=stable upgrade_from_version={{st2kv.system.st2_prev_release}} upgrade_to_version={{st2kv.system.st2_this_release}} chatops=true -a
    ```

6. Assign team to manually test web and flow UIs on all supported distros and browsers.

7. Promote final set of packages from staging to production (st2, mistral, and bwc). Login to packagecloud to check for the new packages in stable and enterprise.
    ```
    st2 run st2cd.st2_release_packages version={{st2kv.system.st2_this_release}} -a
    st2 run st2cd.bwc_release_packages version={{st2kv.system.st2_this_release}} -a
    ```

8. Test the packages after they are promoted to production including manual testing for web/flow UIs. Again, don't forget to provide the correct version (including patch) in the `version` parameter
    ```
    # Community
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-stable-u18 distro=UBUNTU18 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-stable-u16 distro=UBUNTU16 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-stable-el8 distro=RHEL8 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-stable-el6 distro=RHEL6 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test hostname=st2-pkg-stable-el7 distro=RHEL7 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a

    # Basic Enterprise
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_prd_stable}}" hostname=st2-ent-pkg-stable-u18  distro=UBUNTU18 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_prd_stable}}" hostname=st2-ent-pkg-stable-u16  distro=UBUNTU16 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_prd_stable}}" hostname=st2-ent-pkg-stable-el8  distro=RHEL8 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_prd_stable}}" hostname=st2-ent-pkg-stable-el7 distro=RHEL7 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    st2 run st2ci.st2_pkg_e2e_test enterprise=true enterprise_key="{{st2kv.system.enterprise_key_prd_stable}}" hostname=st2-ent-pkg-stable-el6 distro=RHEL6 pkg_env=production release=stable version={{st2kv.system.st2_this_release}} -a
    ```

9. Tag release, update docs, and additional finalize activities (st2, mistral, and bwc). Go to docs sites and make sure docs are updated. Go to pypi to make sure the clients are updated.
    ```
    st2 run st2cd.st2_finalize_release version={{st2kv.system.st2_this_release}} -a
    st2 run st2cd.bwc_finalize_release version={{st2kv.system.st2_this_release}} -a
    st2 run st2cd.docker_finalize_release version={{st2kv.system.st2_this_release}} -a
    ```

10. Create rules to watch release branch to trigger e2e tests appropriately.
    ```
    st2 run st2cd.st2_prep_release_rules version={{st2kv.system.st2_this_release}} prev_version={{st2kv.system.st2_prev_release}} -a
    ```

11. Load fresh copies of st2cd and st2ci. Go into each of these pack directories, ensure they're on `master` branch, do a `git pull` on each, and run `st2ctl reload --register-all` to ensure st2 has loaded everything fresh. This will include the rules that the previous step automatically updated.

12. Manually add release note to the tagged release at the st2 git repo.

13. Update the next development version on master branches. Once master branches are updated with the new dev version, circleci jobs will be kicked off automatically to build the new packages for the development version. Login to circleci and wait for appropriate builds to complete. There should be a build on the master branch for each affected git repos. Rerun the circleci builds as necessary. Login to packagecloud to check for the new packages in staging-unstable and staging-enterprise-unstable. When running the following command, please make sure version is the next ${major}.${minor} version you want on master. For example, if you are releasing 2.0.0 , the version value you want is 2.1.0. If you are releasing 2.1.0, version should be 2.2.0.
    ```
    st2 run st2cd.st2_prep_dev version={{st2kv.system.st2_next_release}} -a
    st2 run st2cd.bwc_prep_dev version={{st2kv.system.st2_next_release}} -a
    ```

> Note that even if you know there will be a follow-up patch release, you should still provide a minor release here. For instance if you are finishing the 2.2.0 release and you know there will be a 2.2.1 release, you should still provide `version=2.3.0`. The 2.2.1 release will be taken care of in the v2.2 branch.

14. Promote st2 dev packages from staging-unstable to unstable and staging-enterprise-unstable to enterprise-unstable. Make sure the circleci jobs from step 13 are completed successfully and the packages are in staging-unstable and staging-enterprise-unstable.
    ```
    # Community
    st2 run st2ci.st2_pkg_test_and_promote hostname=st2-pkg-unstable-u18 distro=UBUNTU18 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote hostname=st2-pkg-unstable-u16 distro=UBUNTU16 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote hostname=st2-pkg-unstable-el8 distro=RHEL8 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote hostname=st2-pkg-unstable-el7 distro=RHEL7 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote hostname=st2-pkg-unstable-el6 distro=RHEL6 release=unstable -a

    # Enterprise
    st2 run st2ci.st2_pkg_test_and_promote_enterprise hostname=st2-ent-pkg-unstable-u18 distro=UBUNTU18 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote_enterprise hostname=st2-ent-pkg-unstable-u16 distro=UBUNTU16 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote_enterprise hostname=st2-ent-pkg-unstable-el8 distro=RHEL8 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote_enterprise hostname=st2-ent-pkg-unstable-el7 distro=RHEL7 release=unstable -a
    st2 run st2ci.st2_pkg_test_and_promote_enterprise hostname=st2-ent-pkg-unstable-el6 distro=RHEL6 release=unstable -a
    ```

15. Prep development version on master branch of st2-dockerfiles. The docker builds will be looking for st2 packages in unstable and enterprise-unstable. This is the reason why we promote the unstable packages in the previous step.
    ```
    st2 run st2cd.docker_prep_dev version={{st2kv.system.st2_next_release}} -a
    ```

16. Re-enable branch protection.

> Note also that these workflows also push directly to `master`, so the previous note about unprotecting and re-protecting `master` applies here as well.

17. Once the process is finished, re-build the `st2cicd` server again to make sure it's based on latest dev staging st2 version.
build_num should be latest CircleCI build number in `st2-packages` master (staging unstable).
    ```
    st2 run st2cicd.build-controller -a
    ```

The workflow will spin up a new `st2cicd` instance, provision & verify it, switch traffic to the new server and destroy the existing server, making sure that running workflows are not lost. Having the `st2cicd` server based on latest packages will help to identify some early bugs.

18. Delete the datastore keys so we won't get messed up in the next release.
    ```
    st2 key delete st2_prev_release
    st2 key delete st2_this_release
    st2 key delete st2_next_release
    ```

# Process for Patch Release

1. For repos that requires fixes/changes, create patch branch for the repos and accumulate the fixes. Be sure to cherry pick the changes back to master. Follow the format vMajor.Minor.Patch (i.e. v2.0.1) for the branch naming as convention so release manager knows this is the branch for the patch release. Update the version appropriately for this repo. This is the responsibility of the developers making the changes/fixes.

NOTE 1: It's also important that you create a corresponding ``StackStorm/st2-packages`` branch which matches the name of the st2 PR branch. For example, if ``StackStorm/st2`` branch name is ``v2.0.1_changes`` you should also create a branch with the same name in ``StackStorm/st2-packages`` repo based on ``v2.0`` branch (``git checkout v2.0 ; git checkout -b v2.0.1_changes ; git push origin v2.0.1_changes``).

This is important since it will ensure StackStorm/st2 PR tests run against the correct StackStorm/st2-packages branch (this is especially important if st2-packages branches contain braking / incompatible changes between releases. In such scenario, st2 PR tests will fail if a corresponding st2-packages branch doesn't exist).

NOTE 2: If you are creating a patch release for two or more major release series at the same time (e.g. v2.9.x and v2.10.x) you need to complete the first 5 steps of the patch release process for older version first (e.g. v2.9.3) before moving to the newer one (e.g. v2.10.3).

The reason for that is https://github.com/StackStorm/bwc-enterprise-packages repository where we don't have a branch per major version (other repositories are not affected and order is not important, but to be on the safe side it's better to complete steps in that order).

2. When ready for patch release, the release manager will create PRs for the affected repos if they're not already done, wait for review to complete, and merge the PRs into the release branch (i.e. v2.0). Please make sure circleci jobs for these affected repos succeeded and new packages are staged at `staging-stable` and/or `staging-enterprise` in packagecloud. `st2` and `st2mistral` are exception since they're built by `st2-packages` and step 4 below will update the version number in `st2-packages` that triggers their built.

3. Set the release version in the datastore so we can just copy and paste the commands below. Change the versions in the examples below accordingly.

    ```
    # Set the version for the PREVIOUS release
    st2 key set st2_prev_release "3.0.0"

    # Set the version for THIS release
    st2 key set st2_this_release "3.1.1"

    # Set mistral required input
    st2 key set st2_this_release_mistral_branch "st2-3.1.0"
    st2 key set st2_this_release_st2_branch "v3.1"
    ```

4. Create release candidate for mistral. For patch releases we want to make sure to specify the `st2_repo_branch` parameter, pointing to `st2` release branch, so that mistral integration tests can run against the intended version of stackstorm:

    ```
    st2 run st2cd.mistral_release_candidate version={{st2kv.system.st2_this_release}} mis_repo_branch={{st2kv.system.st2_this_release_mistral_branch}} st2_repo_branch={{st2kv.system.st2_this_release_st2_branch}} -a
    ```

5. Update the version (i.e. 3.1.1) in the release branches (i.e. v3.1) for any unaffected st2 and bwc (st2 enterprise and bwc ip fabric solution) repos in this patch release. If there are changes for the patch release for a given repo and the version is already updated in that repo, the automation here will skip it. Once versions are updated, circleci jobs will be kicked off automatically to build the new packages for the release version. Login to circleci and wait for appropriate builds to complete. There should be a build on the release branch for each affected git repos. Rerun the circleci builds as necessary. Login to packagecloud to check for the new packages in staging-stable and staging-enterprise.
    ```
    st2 run st2cd.st2_prep_patch version={{st2kv.system.st2_this_release}} -a
    st2 run st2cd.bwc_prep_patch version={{st2kv.system.st2_this_release}} -a
    ```

6. Run steps 5 - 12 from the main release process above.

7. Manually add release note to the tagged release at the st2 git repo.

8. Update changelog in st2 master manually. This is hard to automate since changes not included in this patch is also interleaved here.

9. Delete the datastore keys so we won't get messed up in the next release.
    ```
    st2 key delete st2_prev_release
    st2 key delete st2_this_release
    st2 key delete st2_this_release_mistral_branch
    st2 key delete st2_this_release_st2_branch
    ```

# Manual Testing for Web and Flow UI

1. Install community or enterprise packages to a VM
2. Reboot the VM and make sure st2 services are still running
3. Run self-verification per https://docs.stackstorm.com/troubleshooting/self_verification.html
4. Login to st2 via the web UI
5. Logout and sign back in
6. Navigate to History, Actions, Rules, Docs, Contact Us
7. Go to Actions and test search filter
8. Go to Actions, run an execution of core.local, and view output
9. Go to History, make sure the execution is there, and view output
10. Go to History and rerun the last execution w/ different parameters and view output
11. Go to Rules and test search filter
12. Go to Rules and create a new rule using core.st2.key_value_pair.create to trigger core.local, create a new key, and go to History to make sure the action is executed
13. Symlink the examples pack at /usr/share/doc/st2/examples to /opt/stackstorm/packs and do a st2ctl reload
14. Go to Actions, navigate to the examples pack, click on any mistral workflow(s) and edit. Make sure it routes to the Flow UI and the workflow is displayed.
15. Click on the settings icon and look at the metadata for the workflow.
16. Download the workflow definition.
17. Execute the workflow.
18. Go to Actions, create and run a new workflow.
19. Go to Actions, navigate to the bwc-ipfabric pack, click on configure_fabric and edit. Make sure it routes to the Flow UI and the workflow is displayed.

*Test the above on both Chrome and Safari.*

# Releasing st2web/bwc-ui
With 2.8 there was a major shift in how bwc-ui and st2web are packaged and delivered. The system now uses [lerna](https://github.com/lerna/lerna) to manage the interfaces components and applications. There isn't any automation at the moment for releasing these modules in the st2ci/cd workflows. So for now the release manager needs to release these manually. This is only required if there have been changes in st2web during the previous release.

### System Requirements
* Install node/npm of the correct version (see st2web README)
* You may have to use [n](https://github.com/tj/n), node version management utility, to set the correct version
* Yarn: `npm install -g yarn`
* lerna: `npm install -g lerna`
* Ensure you're logged into NPM mirror with an account that has publish rights to the needed packages. opsadmin is one such account.

### st2web
1. Version st2web, tag release, and create new version of packages: `lerna version`
2. Check and make sure the new packages are created locally: `lerna list -l`
3. Login to npm locally (credential at lastpass): `npm login`
4. Publish modules: `lerna publish from-package`
5. Go to https://www.npmjs.com, search for StackStorm, and ensure new packages are uploaded.

### bwc-ui
Product is now named EWC even though repo is still named `bwc-ui`.
1. Ensure package versions in package.json are the correct (just published) versions.
2. Run `lerna bootstrap` to update the `yarn.lock` file.
3. Commit these changes in PR for merge.

# Release known issues
* When releasing st2client there is likely an issue with test packages that will cause the workflow to fail
* If this release is the first to add support for a particular OS (or OS major version), skip running the upgrade end-to-end tests for it