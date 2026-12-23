[![deutsche Version](https://logos.oxidmodule.com/de2_xs.svg)](README.md)
[![english version](https://logos.oxidmodule.com/en2_xs.svg)](README.en.md)

# 2-factor authentication (one-time password) for OXID eShop

This module provides a 2-factor authentication (time-dependent one-time password / TOTP) for login in front- and backend in addition to username and password.

## Features

- Activation and setup possible in the front and back end
- Authentication is shown for user accounts that have this enabled - otherwise the usual default login.
- Access can be set up in the Auth app by scannable QR code or copyable character string
- Validation of one-time passwords and generation of QR codes are only carried out within the shop - no communication to the outside necessary
- single-use backup codes also allow (limited) login without the authenticator app
- The setting up of the second factor can be made obligatory for admin users.

### Setup
![Setup Backend](assets/setup_backend.jpg "Setup Backend")
![Setup Frontend](assets/setup_frontend.png "Setup Frontend")

### Login
![Login Backend](assets/login_backend.png "Login Backend")
![Login Frontend](assets/login_frontend.png "Login Frontend")

## Using the module

Customers set up the second factor in their account after enabling it. Admins can configure it in the user management area. The setting to require 2FA for admins is under “Extensions → Modules → (D3) second factor – one-time password → Settings”.

The authenticator app generates a new six-digit code every 30 seconds. The module allows for up to two seconds of clock drift. Setup generates and displays ten backup codes. Each code can be used once; generating a new set replaces any remaining codes. Store the codes securely.

After five invalid code attempts, OTP verification is locked for 60 seconds. A successful OTP check resets the failed-attempt counter.

## System requirements

This package requires PHP 8.1 or later and an OXID eShop installed with Composer in one of the following versions:

- 7.0.x
- 7.1.x
- 7.2.x
- 7.3.x
- 7.4.x
- 7.5.x
- 7.6.x

and its requirements.

The Apex (Twig based) theme is supported by default. Other themes may require customisation.

## Getting Started

Open a command line interface and navigate to the shop root directory (parent of source and vendor). Execute the following command. Adapt the paths to your environment.

```
composer require d3/oxid-twofactor-onetimepassword
```

Activate the module in the admin area of the shop in "Extensions -> Modules".

The necessary configuration can be found in the same area in the "Settings" tab.

### Additional installation instructions

- [Customising the database structure](migration/README.en.md)

## Changelog

See [CHANGELOG](CHANGELOG.md) for further information.

## Contributing

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue. Don't forget to give the project a star! Thanks again!

- Fork the Project
- Create your Feature Branch (git checkout -b feature/AmazingFeature)
- Commit your Changes (git commit -m 'Add some AmazingFeature')
- Push to the Branch (git push origin feature/AmazingFeature)
- Open a Pull Request

## License
(status: 2018-10-17)

Distributed under the GPLv3 license.

```
Copyright (c) D3 Data Development (Inh. Thomas Dartsch)

This software is distributed under the GNU GENERAL PUBLIC LICENSE version 3.
```

For full copyright and licensing information, please see the [LICENSE](LICENSE.md) file distributed with this source code.

## Credits

Contributors to this module were:

- Tobias Matthaiou

Thanks to.
