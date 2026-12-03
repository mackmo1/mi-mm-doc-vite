Yes. For Kh doc, use **one GitHub repository containing `client/`, Supabase, and one Vercel project**. Make the new repository your development repository after the move.

Below, `yourdomain.com` means the domain you purchased; it is a placeholder.

1. **Save the current working version.**  
   Commit your latest changes in the old repository and record which commit is currently deployed. Keep the existing deployment running during the move.

2. **Create the new GitHub repository.**  
   Name it after your product or domain. This becomes the permanent repository for development and production.

3. **Copy only the application folder.**  
   Move your existing frontend into `client/` in the new repository. Include its source, assets, configuration, `package.json`, and `package-lock.json`. Add the root README and `.gitignore`.

   Exclude dependencies, generated builds, local environment files, and old deployment configuration. **This creates a clean initial commit; previous commit history remains in the old repository.**

4. **Verify the application before changing its design.**  
   Inside `client/`, restore your local environment variables, then run:

   ```bash
   npm ci
   npm run dev
   npm run build
   ```

   Confirm login, nested notes, the editor, and saving still work. Keep the existing Supabase project so your users and data remain available.

5. **Add the minimum page routing.**  
   Keep the homepage and application in the same React/Vite project.

   | Route | Purpose |
   |---|---|
   | `/` | Public marketing homepage |
   | `/app` | Existing notes workspace, requiring login |
   | `/login` | Login |
   | `/signup` | Registration |
   | `/forgot-password` | Request a recovery email |
   | `/reset-password` | Set a new password |
   | `/privacy` | Privacy information and contact details |

   Preserve existing application routes where needed.

6. **Build one simple, responsive homepage.**  
   Use the content and visual direction we discussed:
   
   - A clear headline explaining mind maps with rich-text notes.
   - One hero image or real product screenshot.
   - A short explanation: thoughts organised like a tree with branches.
   - “Start free” and “Log in” buttons.
   - Brief mentions of the default workspace, mobile-browser support, feedback, and “Mobile app coming soon.”

   If you include the early-registration lifetime-free offer, state exactly what it covers and record eligibility in Supabase at registration.

7. **Finish the minimum launch behaviour.**  
   Ensure signup, login, logout, session restoration, password recovery, and note saving work on desktop and mobile browsers. Check Supabase access policies with two different users to verify their private notes stay separate.

   Keep privileged Supabase keys out of the frontend; use the browser publishable/anon key with appropriate access policies.

8. **Configure email delivery for public users.**  
   If authentication emails are used, configure custom SMTP in Supabase and verify the sender domain. Supabase’s default email service is restricted and intended for testing. [Supabase Docs](https://supabase.com/docs/guides/auth/auth-smtp?utm_source=chatgpt.com)

9. **Configure Vercel routing.**  
   For a React SPA using browser-history routes, create `client/vercel.json`:

   ```json
   {
     "rewrites": [
       { "source": "/(.*)", "destination": "/index.html" }
     ]
   }
   ```

   This lets direct visits and refreshes on `/app` or `/reset-password` load correctly. [vercel.com](https://vercel.com/docs/frameworks/frontend/vite?utm_source=chatgpt.com)

10. **Deploy the new repository to Vercel.**  
    Create a Vercel project connected to the new repository, using:

    | Setting | Value |
    |---|---|
    | Framework | Vite |
    | Root directory | `client` |
    | Build command | `npm run build` |
    | Output directory | `dist` |
    | Production branch | `main` |

    Add the environment variables your application reads. Verify the generated Vercel URL before connecting the domain.

11. **Connect your purchased domain.**  
    Add `yourdomain.com` and `www.yourdomain.com` to that Vercel project. At your domain provider, enter the exact DNS records Vercel shows. Choose one primary address and redirect the other to it. Wait for domain verification and HTTPS to become ready. [vercel.com](https://vercel.com/docs/domains/working-with-domains/add-a-domain?utm_source=chatgpt.com)

12. **Update Supabase authentication URLs.**  
    Set the production Site URL to your custom domain. Allow the exact confirmation and recovery routes implemented by your app, and update any hardcoded redirect URLs. Keep localhost allowed for development. This addresses the earlier issue of recovery emails pointing to localhost. [Supabase Docs](https://supabase.com/docs/guides/auth/redirect-urls?utm_source=chatgpt.com)

13. **Test and complete the switch.**  
    On the custom domain, test registration with a new email, confirmation, login, password reset, note saving, mobile editing, and direct page refreshes.

    Your intended public links will then be:

    | Destination | URL |
    |---|---|
    | Homepage | `https://yourdomain.com/` |
    | Workspace | `https://yourdomain.com/app` |

    After validation, archive the old repository and stop developing there. Use feature branches and Vercel previews in the new repository, then merge approved changes into `main`.

14. **Add Capacitor after the web launch.**  
    Add Capacitor inside `client/`, with `android/`, `ios/`, and `capacitor.config.ts` there. Reuse the application code, configure mobile authentication redirects, and make the mobile app open the workspace/login flow.

    Keep payments and premium features for a later release; the minimum launch above supports the free product you described.