http://valgrind.org/

 valgrind --verbose --trace-children=yes --num-callers=24 --leak-check=full --show-reachable=yes --suppressions=../tools/valgrind/suppressions.txt --gen-suppressions=always ./build/ct_ccf_sandbox_yju_test_agent_1


 --gen-suppressions=yes
