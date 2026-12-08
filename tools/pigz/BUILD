load("@envoy_toolshed//pigz:defs.bzl", "PIGZ_TOOLCHAIN_TYPE", "pigz_toolchain")

pigz_toolchain(
    name = "source_impl",
    pigz = "@pigz",
)

# Only where toolshed has no prebuilt pigz.
toolchain(
    name = "source_toolchain",
    target_compatible_with = ["@platforms//os:macos"],
    toolchain = ":source_impl",
    toolchain_type = PIGZ_TOOLCHAIN_TYPE,
)
