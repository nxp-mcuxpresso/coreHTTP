#
# Copyright 2024 NXP
#
# SPDX-License-Identifier: MIT
#

if (CONFIG_MCUX_COMPONENT_middleware.freertos.corehttp)
    mcux_add_source(
        SOURCES ../corehttp-upstream/source/core_http_client.c
                ../corehttp-upstream/source/include/core_http_client.h
                ../corehttp-upstream/source/include/core_http_client_private.h
                ../corehttp-upstream/source/include/core_http_config_defaults.h
                ../corehttp-upstream/source/interface/transport_interface.h
    )
    mcux_add_include(
        INCLUDES ../corehttp-upstream/source/include
                 ../corehttp-upstream/source/interface
    )
endif()
