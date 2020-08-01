
add_library(effectsettings INTERFACE)

target_include_directories(effectsettings INTERFACE src/audio_effects/ src/hardware/)

add_library(Common STATIC
src/Common/src/Abs_32.c
src/Common/src/Add2_Sat_16x16.c
src/Common/src/Add2_Sat_32x32.c
src/Common/src/AGC_MIX_VOL_2St1Mon_D32_WRA.c
src/Common/src/BP_1I_D16F16C14_TRC_WRA_01.c
src/Common/src/BP_1I_D16F16Css_TRC_WRA_01_Init.c
src/Common/src/BP_1I_D16F16Css_TRC_WRA_01_Private.h
src/Common/src/BP_1I_D16F32C30_TRC_WRA_01.c
src/Common/src/BP_1I_D16F32Cll_TRC_WRA_01_Init.c
src/Common/src/BP_1I_D16F32Cll_TRC_WRA_01_Private.h
src/Common/src/BP_1I_D32F32C30_TRC_WRA_02.c
src/Common/src/BP_1I_D32F32Cll_TRC_WRA_02_Init.c
src/Common/src/BP_1I_D32F32Cll_TRC_WRA_02_Private.h
src/Common/src/BQ_1I_D16F16C15_TRC_WRA_01.c
src/Common/src/BQ_1I_D16F16Css_TRC_WRA_01_Init.c
src/Common/src/BQ_1I_D16F16Css_TRC_WRA_01_Private.h
src/Common/src/BQ_1I_D16F32C14_TRC_WRA_01.c
src/Common/src/BQ_1I_D16F32Css_TRC_WRA_01_init.c
src/Common/src/BQ_1I_D16F32Css_TRC_WRA_01_Private.h
src/Common/src/BQ_2I_D16F16C14_TRC_WRA_01.c
src/Common/src/BQ_2I_D16F16C15_TRC_WRA_01.c
src/Common/src/BQ_2I_D16F16Css_TRC_WRA_01_Init.c
src/Common/src/BQ_2I_D16F16Css_TRC_WRA_01_Private.h
src/Common/src/BQ_2I_D16F32C13_TRC_WRA_01.c
src/Common/src/BQ_2I_D16F32C14_TRC_WRA_01.c
src/Common/src/BQ_2I_D16F32C15_TRC_WRA_01.c
src/Common/src/BQ_2I_D16F32Css_TRC_WRA_01_init.c
src/Common/src/BQ_2I_D16F32Css_TRC_WRA_01_Private.h
src/Common/src/BQ_2I_D32F32C30_TRC_WRA_01.c
src/Common/src/BQ_2I_D32F32Cll_TRC_WRA_01_Init.c
src/Common/src/BQ_2I_D32F32Cll_TRC_WRA_01_Private.h
src/Common/src/CompLim_private.h
src/Common/src/Copy_16.c
src/Common/src/Core_MixHard_2St_D32C31_SAT.c
src/Common/src/Core_MixInSoft_D32C31_SAT.c
src/Common/src/Core_MixSoft_1St_D32C31_WRA.c
src/Common/src/dB_to_Lin32.c
src/Common/src/DC_2I_D16_TRC_WRA_01.c
src/Common/src/DC_2I_D16_TRC_WRA_01_Init.c
src/Common/src/DC_2I_D16_TRC_WRA_01_Private.h
src/Common/src/DelayAllPass_Sat_32x16To32.c
src/Common/src/DelayMix_16x16.c
src/Common/src/DelayWrite_32.c
src/Common/src/Filters.h
src/Common/src/FO_1I_D16F16C15_TRC_WRA_01.c
src/Common/src/FO_1I_D16F16Css_TRC_WRA_01_Init.c
src/Common/src/FO_1I_D16F16Css_TRC_WRA_01_Private.h
src/Common/src/FO_1I_D32F32C31_TRC_WRA_01.c
src/Common/src/FO_1I_D32F32Cll_TRC_WRA_01_Init.c
src/Common/src/FO_1I_D32F32Cll_TRC_WRA_01_Private.h
src/Common/src/FO_2I_D16F32C15_LShx_TRC_WRA_01.c
src/Common/src/FO_2I_D16F32Css_LShx_TRC_WRA_01_Init.c
src/Common/src/FO_2I_D16F32Css_LShx_TRC_WRA_01_Private.h
src/Common/src/From2iToMono_16.c
src/Common/src/From2iToMono_32.c
src/Common/src/From2iToMS_16x16.c
src/Common/src/InstAlloc.c
src/Common/src/Int16LShiftToInt32_16x32.c
src/Common/src/Int32RShiftToInt16_Sat_32x16.c
src/Common/src/JoinTo2i_32x32.c
src/Common/src/LoadConst_16.c
src/Common/src/LoadConst_32.c
src/Common/src/LVC_Core_MixHard_1St_2i_D16C31_SAT.c
src/Common/src/LVC_Core_MixHard_2St_D16C31_SAT.c
src/Common/src/LVC_Core_MixInSoft_D16C31_SAT.c
src/Common/src/LVC_Core_MixSoft_1St_2i_D16C31_WRA.c
src/Common/src/LVC_Core_MixSoft_1St_D16C31_WRA.c
src/Common/src/LVC_Mixer.h
src/Common/src/LVC_Mixer_GetCurrent.c
src/Common/src/LVC_Mixer_GetTarget.c
src/Common/src/LVC_Mixer_Init.c
src/Common/src/LVC_Mixer_Private.h
src/Common/src/LVC_Mixer_SetTarget.c
src/Common/src/LVC_Mixer_SetTimeConstant.c
src/Common/src/LVC_Mixer_VarSlope_SetTimeConstant.c
src/Common/src/LVC_MixInSoft_D16C31_SAT.c
src/Common/src/LVC_MixSoft_1St_2i_D16C31_SAT.c
src/Common/src/LVC_MixSoft_1St_D16C31_SAT.c
src/Common/src/LVC_MixSoft_2St_D16C31_SAT.c
src/Common/src/LVM_FO_HPF.c
src/Common/src/LVM_FO_LPF.c
src/Common/src/LVM_GetOmega.c
src/Common/src/LVM_Mixer_FilterCoeffs.h
src/Common/src/LVM_Mixer_TimeConstant.c
src/Common/src/LVM_Polynomial.c
src/Common/src/LVM_Power10.c
src/Common/src/LVM_Timer.c
src/Common/src/LVM_Timer_Init.c
src/Common/src/LVM_Timer_Private.h
src/Common/src/Mac3s_Sat_16x16.c
src/Common/src/Mac3s_Sat_32x16.c
src/Common/src/Mixer_private.h
src/Common/src/MixInSoft_D32C31_SAT.c
src/Common/src/MixSoft_1St_D32C31_WRA.c
src/Common/src/MixSoft_2St_D32C31_SAT.c
src/Common/src/MonoTo2I_16.c
src/Common/src/MonoTo2I_32.c
src/Common/src/MSTo2i_Sat_16x16.c
src/Common/src/mult3s_16x16.c
src/Common/src/Mult3s_32x16.c
src/Common/src/NonLinComp_D16.c
src/Common/src/PK_2I_D32F32C14G11_TRC_WRA_01.c
src/Common/src/PK_2I_D32F32C30G11_TRC_WRA_01.c
src/Common/src/PK_2I_D32F32CllGss_TRC_WRA_01_Init.c
src/Common/src/PK_2I_D32F32CllGss_TRC_WRA_01_Private.h
src/Common/src/PK_2I_D32F32CssGss_TRC_WRA_01_Init.c
src/Common/src/PK_2I_D32F32CssGss_TRC_WRA_01_Private.h
src/Common/src/Shift_Sat_v16xv16.c
src/Common/src/Shift_Sat_v32xv32.c
)

target_include_directories(Common PUBLIC src/Common/lib/)

add_library(LVREV STATIC 
src/Reverb/src/LVREV_ApplyNewSettings.c   
src/Reverb/src/LVREV_GetControlParameters.c  
src/Reverb/src/LVREV_GetMemoryTable.c  
src/Reverb/src/LVREV_Process.c               
src/Reverb/src/LVREV_Tables.c
src/Reverb/src/LVREV_ClearAudioBuffers.c  
src/Reverb/src/LVREV_GetInstanceHandle.c     
src/Reverb/src/LVREV_Private.h         
src/Reverb/src/LVREV_SetControlParameters.c  
src/Reverb/src/LVREV_Tables.h)

target_include_directories(LVREV PUBLIC src/Reverb/lib/)

target_link_libraries(LVREV Common)

add_library(wmelite_effects src/Wrapper/ReverbLibrary.c src/Wrapper/ReverbLibrary.h)

target_include_directories(wmelite_effects PUBLIC src/Wrapper/)

target_link_libraries(wmelite_effects effectsettings LVREV Common)
