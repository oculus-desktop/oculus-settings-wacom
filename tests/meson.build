# The page's own sources against libwacom's database, with in-memory settings and a cache folder of its own
test_schemas = custom_target(
    'gschemas.compiled',
    output: 'gschemas.compiled',
    command: [find_program('glib-compile-schemas'), '--targetdir=@OUTDIR@', meson.current_source_dir()],
    build_by_default: false,
)

wacom_test = executable(
    'wacom-test',
    'WacomTest.vala',
    plug_files,
    config_file,
    dependencies: plug_deps,
    build_by_default: false,
    install: false,
)

foreach area : ['tools', 'page']
    test(area, wacom_test,
        args: [area],
        depends: test_schemas,
        env: [
            'GSETTINGS_SCHEMA_DIR=' + meson.current_build_dir(),
            'GSETTINGS_BACKEND=memory',
        ],
    )
endforeach
