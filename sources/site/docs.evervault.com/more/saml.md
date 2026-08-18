# Source: https://docs.evervault.com/more/saml

# SAML

SAML

Teams on a custom plan can configure SAML authentication for their team.

By default, users who sign in through their organization's SAML connection are granted **Viewer** membership. To elevate their permissions, a team admin must adjust their role via the **Team Settings** page in the Evervault Dashboard.

SAML is only available for teams on custom plans. Please [contact support](mailto:support@evervault.com) to enable SAML for your team.

## [Prerequisites](https://docs.evervault.com/more/saml#prerequisites)

---

The user configuring SAML from the Evervault Dashboard must be a team admin. You will also need admin access to your IdP to complete the setup from the provider.

By default, the email domain of the admin configuring SAML is allowlisted as a discovery realm. To add further domains please contact Evervault support.

## [Setup](https://docs.evervault.com/more/saml#setup)

---

1. Navigate to **Team Settings -> Security** in the Evervault Dashboard.
2. Click the **Configure** button next to **Single sign-on (SAML)** to begin configuring your SAML connection.

### [Okta](https://docs.evervault.com/more/saml#okta)

---

1. Use the SAML connection details from the Evervault Dashboard to create the connection within Okta.

![A screenshot of the Evervault SAML Config](https://docs.evervault.com/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fsaml-config.0ixjyhk_a2pk..png&w=3840&q=75)

2. Evervault requires that your IdP maps the account's email into the app attribute `email`. To configure this in Okta, navigate to `Sign On` -> `SAML Attributes` -> `Profile attribute statements`. Set the `email` attribute to the value `user.email`.

![A screenshot of the Okta SAML attribute mapping](https://docs.evervault.com/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fsaml-okta-attribute-mapping.0xi-5jalrxe5r.png&w=3840&q=75)

3. Return to the Evervault Dashboard's **Security** page. Input the Okta-generated sign-in URL and x509 certificate. The certificate may be in .PEM or .CER format. If you enable sign-out, you must also provide the Okta-generated sign-out URL.

### [Google](https://docs.evervault.com/more/saml#google)

---

1. Input your SAML sign-in URL and upload your IdP's x509 cert in .PEM or .CER format. Optionally you can enable sign-out and provide a sign-out URL.
2. Press the **Create SAML Connection** button. After the Connection has been created successfully, you will see a "Configured" badge next to SAML settings.
3. Press the **Setting** button to view your Connection's metadata.
4. Evervault only requires a single SAML attribute mapping. To configure this, set the mapping of **Primary email** to the app attribute `email`. Below is an example of what this looks like when using Google as an IdP.

![A screenshot of the Google SAML attribute mapping](https://docs.evervault.com/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fsaml-google-attribute-mapping.0j2739g196fy5.png&w=3840&q=75)

## [IdP-initiated sign-in](https://docs.evervault.com/more/saml#idp-initiated-sign-in)

---

IdP-initiated sign-in is disabled by default, and users must start the SAML flow from the Evervault Dashboard. If you need to support an IdP-initiated flow, [contact our support team](mailto:support@evervault.com).