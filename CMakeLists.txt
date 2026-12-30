CMAKE_MINIMUM_REQUIRED(VERSION 3.12 FATAL_ERROR)
CMAKE_POLICY(VERSION 3.12)
PROJECT(rnn C)

INCLUDE(${CMAKE_INSTALL_PREFIX}/cmake/lua-config.cmake)
INCLUDE(${CMAKE_INSTALL_PREFIX}/share/cmake/torch/TorchConfig.cmake)

# This build is for the CPU only: the CUDA sources (src/rnn.cu, src/generic/cuda) are not built.

SET(WITH_OPENMP ON CACHE BOOL "OpenMP support if available?")
IF (WITH_OPENMP)
  FIND_PACKAGE(OpenMP)
  IF(OPENMP_FOUND)
    MESSAGE(STATUS "Compiling with OpenMP support")
    SET(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} ${OpenMP_C_FLAGS}")
    SET(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} ${OpenMP_EXE_LINKER_FLAGS}")
  ENDIF(OPENMP_FOUND)
ENDIF (WITH_OPENMP)

IF (NOT MSVC)
  SET(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -std=c99 -D_GNU_SOURCE -Wall -Wno-unused-function")
ENDIF ()

SET(src src/rnn.c)
INCLUDE_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR}/src)

SET(luasrc
  init.lua
  AbstractRecurrent.lua
  AbstractSequencer.lua
  AbstractSequencerCriterion.lua
  BiSequencer.lua
  CopyGrad.lua
  Dropout.lua
  ExpandAs.lua
  LookupTableMaskZero.lua
  MaskZero.lua
  MaskZeroCriterion.lua
  Module.lua
  Mufuru.lua
  NormStabilizer.lua
  Recurrence.lua
  RecurrentAttention.lua
  Recursor.lua
  Repeater.lua
  RepeaterCriterion.lua
  SAdd.lua
  SeqBGRU.lua
  SeqBLSTM.lua
  SeqGRU.lua
  SeqLSTM.lua
  Sequencer.lua
  SequencerCriterion.lua
  test/bigtest.lua
  test/test.lua
  VariableLength.lua
  StepLSTM.lua
  RecLSTM.lua
  StepGRU.lua
  RecGRU.lua
  utils.lua
  LinearRNN.lua
  LookupRNN.lua
  ArgMax.lua
  BatchNormalization.lua
  BinaryClassReward.lua
  CategoricalEntropy.lua
  Container.lua
  Criterion.lua
  LookupTable.lua
  NCECriterion.lua
  NCEModule.lua
  ParallelTable.lua
  Reinforce.lua
  ReinforceBernoulli.lua
  ReinforceCategorical.lua
  ReinforceGamma.lua
  ReinforceNormal.lua
  ReverseSequence.lua
  Sequential.lua
  SpatialGlimpse.lua
  TotalDropout.lua
  VRClassReward.lua
  ReverseUnreverse.lua
  measure.lua
  deprecated/SeqLSTMP.lua
  deprecated/SeqReverseSequence.lua
  deprecated/BiSequencerLM.lua
  deprecated/FastLSTM.lua
  deprecated/GRU.lua
  deprecated/LSTM.lua
)

ADD_TORCH_PACKAGE(rnn "${src}" "${luasrc}" "An RNN module for Torch")
TARGET_LINK_LIBRARIES(rnn luaT TH)
IF(LUALIB)
  TARGET_LINK_LIBRARIES(rnn ${LUALIB})
ENDIF()

INSTALL(FILES "README.md" DESTINATION "${Torch_INSTALL_LUA_PATH_SUBDIR}/rnn")
