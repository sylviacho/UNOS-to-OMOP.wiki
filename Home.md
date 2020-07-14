Welcome to the UNOS-to-OMOP wiki!

This is a repository of mappings between concepts in the United Networks of Organ Sharing (UNOS) and Observational Medical Outcomes Partnership (OMOP) standard concepts. 

This project is the first step towards enabling the augmention of the UNOS data with other data sources such as the EHR which would provide additional data to substantiate transplant outcomes analysis. The challenge of augmenting UNOS registry data with other data sources is in the different data structures and coding systems. A solution to this problem could be to transform the disparate data sources into a common data model (CDM) format which involves the process of standardizing the schema and terminology. We chose to standardize the UNOS coding schema to the OMOP standard concepts which is one of the widely accepted CDMs for national initiatives.

# Table of Contents
**Transplant Registry Forms**
* Transplant Candidate Registration (TCR)
  * [Heart](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_HR.csv)
  * [Lung](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_LU.csv)
  * [Heart/Lung](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_HRLU.csv) 
  * [Kidney](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_KI.csv)
  * [Pancreas](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_PAN.csv)
  * [Kidney/Pancreas](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_KIPAN.csv)
  * [Intestine](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_IN.csv)
  * [Liver](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TCR_LIV.csv)
* Transplant Recipient Registration (TRR)
  * [Heart](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_HR.csv)
  * [Lung](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_LU.csv)
  * [Heart/Lung](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_HRLU.csv)
  * [Immunosuppression](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_Immuno.csv)
  * [Kidney](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_KI.csv)
  * [Pancreas](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_PAN.csv)
  * [Kidney/Pancreas](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_KIPAN.csv)
  * [Liver](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_LIV.csv)
  * [Intestine](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRR_IN.csv)
* Transplant Recipient Follow-up (TRF)
  * [Thoracic](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRF_Thor.csv)
  * [Kidney](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRF_KI.csv)
  * [Pancreas](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRF_PAN.csv)
  * [Liver](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRF_LI.csv)
  * [Kidney/Pancreas](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRF_KIPAN.csv)
  * [Immunosuppression](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/TRF_Immuno.csv)
* [Deceased Donor Registration (CDR)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/CDR.csv)
* [Deceased Donor Registration For Tx Centers (CDRTX)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/CDRTX.csv)
* [Serial Data File (DCD)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/DCD.csv)
* [Donor Histocompatibility (DHS)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/DHS.csv)
* [Recipient Histocompatibility (RHS)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/RHS.csv)
* [Liver Recipient Explant Pathology (LIEX)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/LIEX.csv)
* [Living Donor Registration (LDR)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/LDR.csv)
* [Living Donor Follow-up (LDR_F)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/LDR_F.csv)
* [Malignancy (MALa)](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/MALa.csv)

**Lookup Tables**
* [lkup_abnorm_broncho](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_abnorm_broncho.csv)
* [lkup_abo](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_abo.csv)
* [lkup_academic_activity_level](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_academic_activity_level.csv)
* [lkup_academic_activity_level_kip](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_academic_activity_level_kip.csv)
* [Lkup_academic_prg](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/Lkup_academic_prg.csv)
* [lkup_activity_level](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_activity_level.csv)
* [Lkup_acute_rej_epi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/Lkup_acute_rej_epi.csv)
* [lkup_acute_rej_epi_fol](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_acute_rej_epi_fol.csv)
* [lkup_age_unit](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_age_unit.csv)
* [lkup_alocus](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_alocus.csv)
* [lkup_arrhythmia](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_arrhythmia.csv)
* [lkup_arrhythmia_postop](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_arrhythmia_postop.csv)
* [lkup_arterial_recon](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_arterial_recon.csv)
* [lkup_back_table_flush](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_back_table_flush.csv)
* [lkup_biliary_comp_multi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_biliary_comp_multi.csv)
* [lkup_biop_myocar](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_biop_myocar.csv)
* [lkup_biopsy_ty_ddr](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_biopsy_ty_ddr.csv)
* [lkup_blocus](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_blocus.csv)
* [lkup_brain_tumor](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_brain_tumor.csv)
* [lkup_bronc_oblit](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_bronc_oblit.csv)
* [lkup_card_surg_multi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_card_surg_multi.csv)
* [lkup_cig_dur_abstinence](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_cig_dur_abstinence.csv)
* [lkup_cig_pack_yrs](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_cig_pack_yrs.csv)
* [lkup_cognitive_development](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_cognitive_development.csv)
* [lkup_comp_ki_multi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_comp_ki_multi.csv)
* [lkup_comp_li_multi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_comp_li_multi.csv)
* [lkup_cons_not_obt](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_cons_not_obt.csv)
* [lkup_cons_not_req](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_cons_not_req.csv)
* [lkup_coronary_angio](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_coronary_angio.csv)
* [lkup_crossmatch](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_crossmatch.csv)
* [Lkup_crossmatch_src_multi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/Lkup_crossmatch_src_multi.csv)
* [lkup_cwhla](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_cwhla.csv)
* [lkup_death_circum](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_death_circum.csv)
* [lkup_death_circum_drr](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_death_mech_drr.csv)
* [lkup_death_mech](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_death_mech.csv)
* [lkup_death_mech_drr](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_death_mech_drr.csv)
* [lkup_diab_treat_multi](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_diab_treat_multi.csv)
* [lkup_diab_ty](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_diab_ty.csv)
* [lkup_dial_mntdial](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_dial_mntdial.csv)
* [lkup_dial_ty](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_dial_ty.csv)
* [lkup_discard_cd](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_discard_cd.csv)
* [lkup_disease_recurrence](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_disease_recurrence.csv)
* [lkup_don_cod](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_don_cod.csv)
* [lkup_don_cod_drr](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_don_cod_drr.csv)
* [lkup_don_org_liv](https://github.com/sylviacho/UNOS-to-OMOP/blob/master/Mappings/Lookup/lkup_don_org_liv.csv)
* lkup_donor_biopsy_extent
* lkup_dpahla
* lkup_dphla
* lkup_dqahla
* lkup_dqhla
* lkup_drlocus
* lkup_drug
* lkup_ed_level
* lkup_extracranial_cancer
* lkup_feedback_disposition
* lkup_fibrosis
* lkup_field_stat_cd
* lkup_field_stat_insulin
* lkup_flush_soln
* lkup_fol_care_prov
* lkup_folcd
* lkup_form_status
* lkup_func_stat_2005
* lkup_histcancer_site
* lkup_histdiab_dur
* lkup_histhype_dur
* lkup_hla_ty_meth_multi
* lkup_hr_proc
* lkup_hr_proc_ty
* lkup_immuno_maint_response
* lkup_in_caus_grffail
* lkup_in_caus_grffail_fol
* lkup_in_cod
* lkup_in_dgn
* lkup_in_tx_proc
* lkup_incision_pain
* lkup_inotrop_med
* lkup_insdep_dur
* lkup_insurance_loss_multi
* lkup_intracranial_cancer
* lkup_intraop_comp_multi
* lkup_ki_caus_grffail
* lkup_ki_caus_grffail_fol
* lkup_ki_cod
* lkup_ki_dgn
* lkup_ki_glumero
* lkup_ki_proc
* lkup_ki_proc_ty
* lkup_ki_pump_device
* lkup_kp_cod
* lkup_kp_proc
* lkup_kp_tx_ty
* lkup_ldr_li_proc
* lkup_ldr_lu_proc
* lkup_li_cod
* lkup_li_dgn
* lkup_li_proc_ty
* lkup_liv_don_cod
* lkup_liv_don_rel
* lkup_liver_perfusion
* lkup_lu_chestxray
* lkup_lu_comp_reason_multi
* lkup_lu_proc
* lkup_lu_proc_ldr
* lkup_lung_surg_multi
* lkup_lv_eject_meth
* lkup_lvad
* lkup_malig_LIIN_multi
* lkup_malig_multi
* lkup_malig_tumor_ty
* lkup_marital_stat
* lkup_med_cond
* lkup_medexam_report
* lkup_meth_blood_sug_ctl_multi
* lkup_motor_development
* lkup_not_recovered
* lkup_not_working_ld
* lkup_number_of_tumors
* lkup_org_disposition
* lkup_org_rec_on
* lkup_oth_comp_multi
* lkup_pa_caus_grffail
* lkup_pa_caus_grffail_fol
* lkup_pa_cod
* lkup_pa_dgn
* lkup_pa_duct_mgmt
* lkup_pa_grf_place
* lkup_pa_tx_ty_par
* lkup_pa_ven_vasc
* lkup_pathology
* lkup_physical_capacity_ld
* lkup_portal_infiltrates
* lkup_prev_preg
* lkup_prim_graft_failure
* lkup_prim_src_pay
* lkup_prior_sterno
* lkup_prior_thora
* lkup_px_stat_don
* lkup_px_stat_don_ldf
* lkup_px_stat1
* lkup_race_subcat_multi
* lkup_readmit_li_multi
* lkup_readmit_multi
* lkup_rec_on_ice
* lkup_rec_on_pump
* lkup_recov_not_tx
* lkup_recov_other
* lkup_rvad
* lkup_sacrifice_lobe
* lkup_serology_stat
* lkup_serology_stat_fol
* lkup_skin_cancer
* lkup_split_ty_partial
* lkup_split_ty_split
* lkup_state
* lkup_tah
* lkup_tgt_cell_src_multi
* lkup_th_cod
* lkup_th_dgn
* lkup_thorac_tubes
* lkup_time_zone
* lkup_titer_val
* lkup_transfus
* lkup_tumor_location
* lkup_tumor_necrosis
* lkup_tumor_ty
* lkup_urine_protein
* lkup_vad_device_ty
* lkup_vasc_comp_ki_multi
* lkup_vasc_comp_li_multi
* lkup_vascular_invasion
* lkup_vent_support
* lkup_vent_timeframe
* lkup_ventilator_mode
* lkup_wkgrp_hla
* lkup_wl_org
* lkup_work_income_ld
* lkup_worst_tumor_differentiation
* lkup_ynunknd

 
