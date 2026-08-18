# Source: https://docs.evervault.com/developers/sandbox

# Sandbox

Sandbox

Evervault's Sandboxes provide isolated environments for testing and validating configurations without affecting production. Unlike regular apps, they grant access to all [Platform](https://evervault.com/pricing) features, enabling advanced testing. Sandboxes include specialized tools like [simulating card updates](https://docs.evervault.com/cards/card-account-updater#testing), [Apple Pay test cards](https://docs.evervault.com/cards/apple-pay#testing-sandbox), and triggering webhook events to refine integrations before going live. This ensures development and production stay separate, protecting production data while fully utilizing Evervault's features for comprehensive testing.

Encrypt and decrypt actions are tied to app keys. Any data you encrypt with a sandbox app can only be decrypted with that same app key. This helps preserve the separation between sandbox and production apps (data can't accidentally be encrypted or decrypted across them).

## [Sandbox vs. Production](https://docs.evervault.com/developers/sandbox#sandbox-vs-production)

---

| Sandbox | Production |
| --- | --- |
| Designed for testing, experimentation, and validation in a safe environment. Ideal for testing new features and integrations and evaluating Platform features (e.g., 3D Secure, Card Account Updater, etc.). | Used for live business operations, handling real user data, and ensuring the reliability and performance of your services. |
| Data and metrics are isolated from production, ensuring that test results do not affect live data or operations. | Handles real-world data with no cross-contamination from test environments, ensuring accurate analytics and reporting. |
| Full range of Evervault features, including Platform features, are available for thorough testing and evaluation. | Evervault products and any Platform features that have been enabled on your account. |
| Minimizes risk by isolating errors, bugs, and issues within the sandbox environment, preventing them from affecting production. | Focuses on minimizing downtime and ensuring that changes are thoroughly tested before deployment to maintain high reliability. |

## [Creating a sandbox app](https://docs.evervault.com/developers/sandbox#creating-a-sandbox-app)

---

You can create a sandbox app from within the [Evervault Dashboard](https://app.evervault.com/apps) by checking the **Sandbox mode** checkbox when creating a new app. You can open the app create modal by opening the app switcher dropdown and selecting **\+ New App**.

![A screenshot of the app creation modal with the sandbox mode checkbox checked.](https://docs.evervault.com/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Fsandbox-modal.0gkyd7jh_g~~7.png&w=3840&q=75)

## [Best practices when using sandbox apps](https://docs.evervault.com/developers/sandbox#best-practices-when-using-sandbox-apps)

---

Sandboxes retain the full suite of functionalities available in a production environment. This feature-rich setup allows you to replicate your production environment precisely, enabling thorough testing and validation. However, to maximize the benefits of using sandboxes, consider the following best practices:

1. Separate testing and production data: always use a sandbox to test changes, ensuring that your production configuration and data remain untouched. This separation prevents any accidental data corruption or configuration issues in your live environment.
2. Test with confidence: use the sandbox environment to test any changes or updates thoroughly. By doing so, you can confidently apply these changes to your production environment, knowing they've been vetted in an isolated environment.
3. Mirror production configurations: when creating a sandbox, mirror your production environment as closely as possible. This practice ensures that the testing outcomes are reliable and applicable to your live environment.
4. Naming conventions: Use consistent naming conventions to clearly differentiate between your sandbox and production environments. This practice aids in avoiding confusion when switching between apps.
5. Replicate and deploy: after testing and validating your configurations in your sandbox, replicate the settings to your app. This approach minimizes downtime and ensures a smooth transition from testing to production.

By following the outlined practices and leveraging sandboxes effectively, you can ensure a smooth, risk-free development process while maintaining the integrity of your production environment. As Evervault continues to evolve, sandboxes remain a cornerstone for testing and evaluating new features, giving you the confidence to innovate without hesitation.