# Makefile for installing and uninstalling data files

SHELL=@SHELL@


install:
	$(SHELL) ./../mkinstalldirs $(pkgdatadir)
	$(SHELL) ./../mkinstalldirs $(pkgdatadir)/data
	cp -r images $(pkgdatadir)/data/
	cp -r music  $(pkgdatadir)/data/
	cp -r sounds $(pkgdatadir)/data/


# Directories in EXTRA_DIST doen't work?
dist-hook:
	cp -r images $(distdir)
	cp -r music  $(distdir)
	cp -r sounds  $(distdir)


uninstall:
	@echo "Removing $(pkgdatadir) ..."
	rm -rf $(pkgdatadir)

