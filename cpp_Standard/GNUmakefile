include Makefile

# Configuration-only regression: no MPI runtime or scientific libraries required.
config-test:
	@set -eu; test_bin=$$(mktemp /tmp/fq-legacy-config-XXXXXX); \
	    trap 'rm -f "$$test_bin"' EXIT; \
	    $(CXX) $(CPPFLAGS) -std=c++17 -Wall -Wextra -Werror \
	    src/RuntimeConfig.cpp src/LegacyRuntimeAdapter.cpp \
	    src/RuntimeScientificOverrides.cpp tests/RuntimeConfigTest.cpp -o "$$test_bin"; \
	    "$$test_bin"

# Exercise Stage 1 with the same objects and scientific libraries as the pipeline.
stage1-test: $(filter-out main.o,$(OBJS))
	@set -eu; test_dir=$$(mktemp -d /tmp/fq-stage1-tests-XXXXXX); \
	    trap 'rm -rf "$$test_dir"' EXIT; \
	    $(AR) rcs "$$test_dir/pipeline.a" $^; \
	    for test in FitsSipHeaderTest AstrometryDynamicCapacityTest EntropyDefectMaskTest; do \
	        $(CXX) $(CPPFLAGS) $(filter-out -MMD -MP,$(CXXFLAGS)) $(LDFLAGS) \
	            "tests/$$test.cpp" "$$test_dir/pipeline.a" $(LDLIBS) -o "$$test_dir/$$test"; \
	        "$$test_dir/$$test"; \
	    done

.PHONY: config-test stage1-test
