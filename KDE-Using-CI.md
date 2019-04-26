
Some instructions listed in https://phabricator.kde.org/T3689, https://invent.kde.org/sysadmin/ci-tooling/wikis/CI-On-Local-Machine

Outside of CI:

  - Create CI
     * Check https://build.kde.org/job/Applications/job/konsole/ for CI name
     * docker pull kdeorg/ci-suse-qt510
     * docker run -it kdeorg/ci-suse-qt510 bash

  * docker ps
  * docker images
  * docker run -ti 8832876a8553 bash
  * docker images
  * docker ps -a #show all containers
  * docker attach ####


----

Once inside the CI:

  - Use zypper to install other apps
    - Note you don't want to update system as it will no reflect the CI
  - Changes made are saved to container (not image)
    - docker attach 23b76d21d447

  - git clone git://anongit.kde.org/$repository
  - cd $repository
  - git clone git://anongit.kde.org/sysadmin/ci-tooling
  - cd ci-tooling
  - git clone git://anongit.kde.org/sysadmin/repo-metadata
  - git clone git://anongit.kde.org/kde-build-metadata
  - python ci-tooling/helpers/prepare-dependencies.py --product Applications --project kcalcore --branchGroup kf5-qt5 --platform SUSEQt5.9 --environment production --installTo ~/install-prefix/
  - python ci-tooling/helpers/configure-build.py --product Applications --project kcalcore --branchGroup kf5-qt5 --platform SUSEQt5.9 --installTo ~/install-prefix/
  - python ci-tooling/helpers/compile-build.py  --product Applications --project kcalcore --branchGroup kf5-qt5 --platform SUSEQt5.9 --usingInstall ~/install-prefix/
  - python ci-tooling/helpers/install-build.py  --product Applications --project kcalcore --branchGroup kf5-qt5 --platform SUSEQt5.9 --installTo ~/install-prefix/
  - python ci-tooling/helpers/create-abi-dump.py --buildLog $yourLogFile --environment production --usingInstall ~/install-prefix/%