It seems like there are special provisions for handling comments that
starts with "//&" because references to symbols within these comments
are actually found and registered. They will be affected by renames
and local motions.

This should be evident in the parsers, but I haven't checked.
