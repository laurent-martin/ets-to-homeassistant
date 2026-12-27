# Changes (Release notes)

* 0.2.1

  * New Features:
    * the `.exe` files for Windows are built by GitHub Actions and attached to the release, no longer in the repository
  * Issues Fixed:
    * custom method `TheFelix93.rb`: a function with a group address without datapoint type no longer stops the tool, the address is ignored (issue 27)

* 0.2

  * New Features:
    * password protected projects, ETS 5 and ETS 6: the password is asked on the console (TheFelix93)
    * custom method `TheFelix93.rb`: RGB and tunable white lights, shutters, climate, sensors, switches, numbers, see [docs/TheFelix93.md](https://github.com/laurent-martin/ets-to-homeassistant/blob/master/docs/TheFelix93.md) (TheFelix93)
    * GUI and `.exe` files for Windows, in the repository only, not in the gem (TheFelix93)
    * datapoint type 1.007 is mapped to `move_short_address` (Superwallah)
    * option `--output` creates the folder of the file
    * ETS function type "switchable socket" (ETS 6) creates a `switch`
  * Issues Fixed:
    * help of option `--output`
    * a function of a type unknown to the tool no longer stops it: the function is reported and skipped
  * Breaking Changes:
    * Ruby 3.0 or later is required

* 0.1

  * New Features:
    * initial version number
    * option `--sort-by-name` to sort by object names in domains
  * Issues Fixed:
    * n/a
  * Breaking Changes:
    * Changed format for custom code and how data is passed back (`:custom` -> `:ha`, etc...)
    * Custom function now access data through methods instead of hash
