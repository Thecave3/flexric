# SPDX-License-Identifier: LicenseRef-CSSL-1.0

# Generated from e3sm_spectrum.asn with
#
#   asn1c -pdu=all -no-gen-BER -no-gen-UPER -no-gen-OER -no-gen-JER \
#         -fno-include-deps -fcompound-names -findirect-choice -no-gen-example \
#         -D compiled_output e3sm_spectrum.asn
#
# The output is committed, as it is for every other service model here.
#
# e3sm_spectrum.asn is a shared schema, kept byte-identical with the gNB's and
# the dApps' copies, so it declares types this side never sends (the sensing
# indication, the dApp control). asn1c generates all of them; only the report
# and xApp-control chain is compiled in here, with the ASN.1 runtime that
# asn1c wrote next to it. The runtime inside libe3's E2SM-DAPP codec is private
# to libe3 and comes from another asn1c, with other struct layouts.

set(ASN_DAPP_XAPP_SRC
  compiled_output/Spectrum-PRBBlacklistReport.c
  compiled_output/Spectrum-DAppReportPayload.c
  compiled_output/Spectrum-DAppReportData.c
  compiled_output/Spectrum-PRBBlockedControl.c
  compiled_output/Spectrum-ConfigControl.c
  compiled_output/Spectrum-XAppControlPayload.c
  compiled_output/Spectrum-XAppControlData.c
)

set(ASN_DAPP_XAPP_RUNTIME_SRC
  compiled_output/ANY.c
  compiled_output/ANY_aper.c
  compiled_output/ANY_xer.c
  compiled_output/aper_decoder.c
  compiled_output/aper_encoder.c
  compiled_output/aper_opentype.c
  compiled_output/aper_support.c
  compiled_output/asn_application.c
  compiled_output/asn_bit_data.c
  compiled_output/asn_codecs_prim.c
  compiled_output/asn_codecs_prim_xer.c
  compiled_output/asn_internal.c
  compiled_output/asn_random_fill.c
  compiled_output/asn_SEQUENCE_OF.c
  compiled_output/asn_SET_OF.c
  compiled_output/ber_tlv_length.c
  compiled_output/ber_tlv_tag.c
  compiled_output/BIT_STRING.c
  compiled_output/BIT_STRING_print.c
  compiled_output/BIT_STRING_rfill.c
  compiled_output/BIT_STRING_xer.c
  compiled_output/BOOLEAN.c
  compiled_output/BOOLEAN_aper.c
  compiled_output/BOOLEAN_print.c
  compiled_output/BOOLEAN_rfill.c
  compiled_output/BOOLEAN_xer.c
  compiled_output/constr_CHOICE.c
  compiled_output/constr_CHOICE_aper.c
  compiled_output/constr_CHOICE_print.c
  compiled_output/constr_CHOICE_rfill.c
  compiled_output/constr_CHOICE_xer.c
  compiled_output/constr_SEQUENCE.c
  compiled_output/constr_SEQUENCE_aper.c
  compiled_output/constr_SEQUENCE_OF.c
  compiled_output/constr_SEQUENCE_OF_aper.c
  compiled_output/constr_SEQUENCE_OF_xer.c
  compiled_output/constr_SEQUENCE_print.c
  compiled_output/constr_SEQUENCE_rfill.c
  compiled_output/constr_SEQUENCE_xer.c
  compiled_output/constr_SET_OF.c
  compiled_output/constr_SET_OF_aper.c
  compiled_output/constr_SET_OF_print.c
  compiled_output/constr_SET_OF_rfill.c
  compiled_output/constr_SET_OF_xer.c
  compiled_output/constr_TYPE.c
  compiled_output/constraints.c
  compiled_output/EXTERNAL.c
  compiled_output/GraphicString.c
  compiled_output/INTEGER.c
  compiled_output/INTEGER_aper.c
  compiled_output/INTEGER_print.c
  compiled_output/INTEGER_rfill.c
  compiled_output/INTEGER_xer.c
  compiled_output/NativeInteger.c
  compiled_output/NativeInteger_aper.c
  compiled_output/NativeInteger_print.c
  compiled_output/NativeInteger_rfill.c
  compiled_output/NativeInteger_xer.c
  compiled_output/OBJECT_IDENTIFIER.c
  compiled_output/OBJECT_IDENTIFIER_print.c
  compiled_output/OBJECT_IDENTIFIER_rfill.c
  compiled_output/OBJECT_IDENTIFIER_xer.c
  compiled_output/ObjectDescriptor.c
  compiled_output/OCTET_STRING.c
  compiled_output/OCTET_STRING_aper.c
  compiled_output/OCTET_STRING_print.c
  compiled_output/OCTET_STRING_rfill.c
  compiled_output/OCTET_STRING_xer.c
  compiled_output/OPEN_TYPE.c
  compiled_output/OPEN_TYPE_aper.c
  compiled_output/OPEN_TYPE_xer.c
  compiled_output/per_decoder.c
  compiled_output/per_encoder.c
  compiled_output/per_opentype.c
  compiled_output/per_support.c
  compiled_output/xer_decoder.c
  compiled_output/xer_encoder.c
  compiled_output/xer_support.c
)

add_library(e2sm_dapp_e3_spectrum_asn1_obj STATIC ${ASN_DAPP_XAPP_SRC} ${ASN_DAPP_XAPP_RUNTIME_SRC})

target_include_directories(e2sm_dapp_e3_spectrum_asn1_obj PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/compiled_output)

target_compile_options(e2sm_dapp_e3_spectrum_asn1_obj PUBLIC "-DASN_DISABLE_OER_SUPPORT")
target_compile_options(e2sm_dapp_e3_spectrum_asn1_obj PUBLIC "-DASN_DISABLE_JER_SUPPORT")
target_compile_options(e2sm_dapp_e3_spectrum_asn1_obj PRIVATE -Wno-missing-field-initializers -Wno-unused-parameter -fPIC -fvisibility=hidden)
