Upgrade vcpkg port to use thirdparty library.
1. Open vcpkg/ports/<package_name>/ .
   a. update the vcpkg_from_github() function in portfile.cmake file .
      I.   In the function update the REPO Name required repo (ex: Apra-Labs/openh264) .
      II.  Update REF to the required commit to extract the source code .
      III. calcaulate sha512 value for the above commit .
      IV.  changes the HEAD_REF to the target branch name of given repo .
   b. Update the version-date and port version in vcpkg/ports/<package_name>/vcpkg.json file.
2. Update the baseline and port version in vcpkg/version/baseline.json file .
3. commit the following vcpkg code.(Needs to be done)
4. Now generate git-tree hash using the command: git rev-parse HEAD:ports/<package_name>
5. Update git-tree with above generated hash, version-date and port-version in vcpkg/versions/<initial of package_name>/package_name.json file
6. commit and push the code the vcpkg code .
6. Update Aprapipes/base/vcpkg.json file: Change the builtin-baseline with the latest commit ID of vcpkg, also change the vcpkg submodule point to the latest commit.

References: https://devblogs.microsoft.com/cppblog/registries-bring-your-own-libraries-to-vcpkg/

      
