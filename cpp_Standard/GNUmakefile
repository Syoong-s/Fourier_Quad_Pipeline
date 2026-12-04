include Makefile

# Exercise the Type 4 selector and the shared PSF selection routines.
stage5-selection-test: src/process_main/PSFMorphology.o src/process_main/PSFStarSelection.o src/process_main/LinearSolve.o
	@set -eu; test_dir=$$(mktemp -d /tmp/fq-stage5-selection-XXXXXX); \
	    trap 'rm -rf "$$test_dir"' EXIT; \
	    for test in PSFMorphologyTest PSFStarSelectionTest; do \
	        $(CXX) $(CPPFLAGS) $(filter-out -MMD -MP,$(CXXFLAGS)) $(LDFLAGS) \
	            "tests/$$test.cpp" $^ $(LDLIBS) -o "$$test_dir/$$test"; \
	        "$$test_dir/$$test"; \
	    done

.PHONY: stage5-selection-test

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
