Install Guide

-- Requirements:
    -- Linux

Debian based distributions (heavy recommended debian stable, it's the distribution we use to set minimum requirements)

Recommendation: Use apt-get with stable source list instead of install packages. We recommend the latest stable version of your distribution. We usually update requirements to the lastest stable Debian version. Avoid mixing stable with experimental packages as it may break your linux OS.

Debian 10.x (you will need to use su to install the packages)

`apt-get update`
`apt-get install git clang cmake make gcc g++ libmariadbclient-dev libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev mariadb-server p7zip default-libmysqlclient-dev binutils-dev libiberty-dev libace-dev`
`update-alternatives --install /usr/bin/cc cc /usr/bin/clang 100`
`update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang 100`

Ubuntu 19.10/20.04 (you will need to use sudo to install the packages).

`apt-get update
apt-get install git clang cmake make gcc g++ libmariadbclient-dev libssl-dev libbz2-dev libreadline-dev libncurses-dev libboost-all-dev mariadb-server p7zip libmariadb-client-lgpl-dev-compat binutils-dev libiberty-dev libace-dev
update-alternatives --install /usr/bin/cc cc /usr/bin/clang 100
update-alternatives --install /usr/bin/c++ c++ /usr/bin/clang 100`

    -- Windows

Coming Soon!