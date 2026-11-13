outdir ?= rpmbuild/SRPMS
name   := h3lib
spec   := rpm/$(name).spec
date   := $(shell date +"%a %b %d %Y")
rpmdir := $(shell pwd)

# COPR's make_srpm mock chroot is minimal and ships WITHOUT git. Every
# $(shell git ...) below then fails with "command not found" -> returns EMPTY
# -> srctree collapses to just .git -> the tarball drops GNUmakefile/etc ->
# %build dies at 'make dist_bins'. Ensure git exists at PARSE time, before the
# := assignments expand (installing it inside a recipe is too late). No-op
# wherever git is already present, e.g. local builds.
_ensure_git := $(shell command -v git >/dev/null 2>&1 || dnf -y install git-core >/dev/null 2>&1 || yum -y install git-core >/dev/null 2>&1)

git_hash    := $(shell git rev-parse --short=8 HEAD)
major_num   := 4
minor_num   := 1
patch_num   := 0
build_num   := 12
version     := $(major_num).$(minor_num).$(patch_num)
ver_build   := $(version)-$(build_num)
name_ver    := $(name)-$(ver_build)
rpm_src_dir := rpmbuild/SOURCES/$(name)-$(version)
srctree     := .git $(shell git ls-tree HEAD | awk '$$2 != "commit" { print $$4 }')
release     := $(shell if [ -x /bin/rpmspec ] ; then \
                   /bin/rpmspec -q rpm/$(name).spec | head -1 | sed 's/.*999.999-99999.//' | sed 's/.src//' ; fi)

.PHONY: srpm
srpm: $(outdir)/$(name_ver).$(release).src.rpm

$(outdir)/$(name_ver).$(release).src.rpm: rpmbuild/SOURCES/$(name_ver).tar.gz
	mkdir -p $(outdir)
	/bin/rpmbuild --root $(rpmdir) -D'_topdir rpmbuild' -D'_srcrpmdir $(outdir)' -D'_sourcedir rpmbuild/SOURCES' -bs rpmbuild/SPECS/$(name).spec

rpmbuild/SOURCES/$(name_ver).tar.gz:
	mkdir -p rpmbuild/RPMS rpmbuild/SRPMS rpmbuild/BUILD rpmbuild/SOURCES rpmbuild/SPECS
	sed -e "s/99999/$(build_num)/" \
	    -e "s/999.999/$(version)/" \
	    -e "s/Sat Jan 01 2000/$(date)/" < rpm/$(name).spec > rpmbuild/SPECS/$(name).spec
	mkdir -p $(rpm_src_dir)/include
	mkdir -p $(rpm_src_dir)/src/h3lib
	for i in $(srctree) ; do ln -sf ../../../$$i $(rpm_src_dir) ; done
	ln -sf ../../../../../src/h3lib/lib $(rpm_src_dir)/src/h3lib/lib
	sed -e "s/@H3_VERSION_MAJOR@/$(major_num)/" -e "s/@H3_VERSION_MINOR@/$(minor_num)/" -e "s/@H3_VERSION_PATCH@/$(patch_num)/" src/h3lib/include/h3api.h.in > src/h3lib/include/h3api.h
	ln -sf ../../../../src/h3lib/include $(rpm_src_dir)/include/h3lib
	( cd rpmbuild/SOURCES && tar chzf $(name_ver).tar.gz --exclude=".*.sw*" $(name)-$(version) && rm -r -f $(name)-$(version) )

.PHONY: spec_version
spec_version:
	@echo "$(name)_dep := $(major_num).$(minor_num)"
.PHONY: spec_build
spec_build:
	@echo "$(name)_build := $(ver_build)"
