include ../../Makefile.Common

# `go mod download` only reads go.mod, so the lint-and-format modfile is downloaded separately.
moddownload: moddownload-lint-format

.PHONY: moddownload-lint-format
moddownload-lint-format:
	$(GOCMD) mod download -modfile=$(LINT_FORMAT_MOD_FILE)
