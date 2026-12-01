# Makefile for regression test

ROOT_DIR = ../..

include $(ROOT_DIR)/Makefile.global

# Make sure foreign_data_wrapper tests fail as expected
unexport MOTHERDUCK_TOKEN
unexport motherduck_token

check-regression-duckdb:
	TEST_DIR=$(CURDIR) $(pg_regress_installcheck) \
	--encoding=UTF8 \
	--no-locale \
	--temp-instance=./tmp_check \
	--temp-config regression.conf \
	--load-extension=pg_duckdb \
	$(if $(TEST),setup $(TEST),--schedule=schedule)

# IvorySQL-specific: Oracle types x pg_duckdb execution paths.
#
# --temp-instance is not usable: the cluster pg_regress initdb's itself is in
# native PG mode, SET ivorysql.compatible_mode = oracle is rejected outright,
# and the whole suite is useless. So this is an installcheck against an
# ALREADY-RUNNING IvorySQL instance.
#
# Prerequisites:
#   1. instance initdb'ed in Oracle mode (IvorySQL initdb default)
#   2. shared_preload_libraries = 'liboracle_parser,ivorysql_ora,pg_duckdb'
#   3. PGHOST / PGPORT / PGUSER point at that instance; the role can create
#      databases and extensions
# Remaining GUCs (force_execution, unsafe_allow_execution_inside_functions)
# are SET by the test itself; no server config changes needed.
#
# The server's IvorySQL major version selects the expected output. Keep the
# schedule and SQL shared so both versions exercise the same Oracle behavior.
# Usage:
#   PGPORT=1521 make -C test/regression check-regression-ivorysql PG_CONFIG=/path/to/pg_config
check-regression-ivorysql:
	@ivory_major=$$("$(bindir)/psql" -XAt -w -d postgres -v ON_ERROR_STOP=1 \
		-c "SELECT pg_catalog.substring(pg_catalog.version(), 'IvorySQL ([0-9]+)[.]')") || exit 1; \
	case "$$ivory_major" in \
		1) expected_dir=. ;; \
		6) expected_dir=ivorysql/6; set -- --expecteddir="$$expected_dir" ;; \
		"") echo "The target server is not IvorySQL." >&2; exit 1 ;; \
		*) echo "No Oracle regression baseline for IvorySQL $$ivory_major (supported: 1, 6)." >&2; exit 1 ;; \
	esac; \
	if ! test -f "$$expected_dir/expected/ivorysql_oracle_types.out"; then \
		echo "Missing Oracle regression baseline in $$expected_dir for IvorySQL $$ivory_major." >&2; exit 1; \
	fi; \
	echo "Using IvorySQL $$ivory_major Oracle regression baseline ($$expected_dir)."; \
	export TEST_DIR="$(CURDIR)"; \
	$(pg_regress_installcheck) \
	"$$@" \
	--encoding=UTF8 \
	--no-locale \
	--load-extension=pg_duckdb \
	$(if $(TEST),$(TEST),--schedule=schedule_ivorysql)

clean-regression:
	rm -fr $(CURDIR)/tmp_check
	rm -fr $(CURDIR)/log
	rm -fr $(CURDIR)/results
	rm -f  $(CURDIR)/regression.diffs
	rm -f  $(CURDIR)/regression.out
