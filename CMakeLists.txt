#
# Copyright 2024-2026 NXP
#
# SPDX-License-Identifier: BSD-3-Clause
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

    # coreHTTP upstream (3rd party): IAR may emit Pe186 ("pointless comparison ... always true")
    # for an always-true assert in core_http_client.c when building with warnings-as-errors.
    # Keep this suppressed in the NXP integration layer until the upstream fix is in the
    # pinned coreHTTP.
    mcux_add_iar_configuration(
      CC "--diag_suppress=Pe186"
    )
endif()
