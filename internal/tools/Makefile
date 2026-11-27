include ../../Makefile.Common

# `go mod download` only reads go.mod, so the golangci-lint modfile is downloaded separately.
moddownload: moddownload-lint

.PHONY: moddownload-lint
moddownload-lint:
	$(GOCMD) mod download -modfile=$(LINT_MOD_FILE)
