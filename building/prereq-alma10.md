aliBuild Prerequisites for Alma 10
====================================

## Install or Upgrade the Required Packages

The same commands work on Rocky Linux and Red Hat Enterprise Linux 10. `crb enable` picks the right name for the CodeReady Builder repository on each of them. On RHEL it calls `subscription-manager`, so the machine needs an active subscription.

With root permissions, i.e. `sudo` or as `root` install the prerequisites using:

<!-- Dockerfile RUN_INLINE -->
```bash
dnf install -y dnf-plugins-core https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm
dnf update -y
crb enable
dnf group install -y 'Development Tools'
cat << EOF > /etc/yum.repos.d/alice-system-deps.repo
[alice-system-deps]
name=alice-system-deps
baseurl=https://s3.cern.ch/swift/v1/alibuild-repo/RPMS/o2-full-deps_el10.x86-64/
enabled=1
gpgcheck=0
EOF
dnf update -y
dnf install -y alice-o2-full-deps alibuild
```

You are now ready to [start building ALICE software](README.md#get-or-upgrade-alibuild)
