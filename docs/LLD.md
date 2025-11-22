# Low Level Design (LLD) - Dionysus2 Application

## 1. Technical Implementation Details

### 1.1 Project Structure
```
dionysus2/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── (protected)/        # Protected routes
│   │   ├── api/               # API routes
│   │   ├── sign-in/           # Authentication pages
│   │   └── sign-up/
│   ├── components/            # Reusable UI components
│   │   └── ui/               # Radix UI components
│   ├── hooks/                # Custom React hooks
│   ├── lib/                  # Utility libraries
│   ├── server/               # Server-side code
│   │   └── api/              # tRPC routers
│   ├── styles/               # Global styles
│   └── trpc/                 # tRPC client setup
├── prisma/                   # Database schema
├── public/                   # Static assets
└── docs/                     # Documentation
```

## 2. Database Design

### 2.1 Core Entities

#### User Entity
```typescript
model User {
  id               String   @id @default(cuid())
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt
  imageUrl         String?
  firstName        String?
  lastName         String?
  emailAddress     String   @unique
  credits          Int      @default(150)
  
  // Relations
  userToProjects   UserToProject[]
  questions        Question[]
  meetings         Meeting[]
  stripeTransactions StripeTransaction[]
}
```

#### Project Entity
```typescript
model Project {
  id               String   @id @default(cuid())
  name             String
  githubUrl        String?
  documentation    String?  @db.Text
  mermaidGraph     String?
  createdAt        DateTime @default(now())
  updatedAt        DateTime @updatedAt
  deletedAt        DateTime?
  
  // Relations
  userToProjects   UserToProject[]
  meetings         Meeting[]
  questions        Question[]
  commits          Commit[]
  sourceCodeEmbeddings SourceCodeEmbedding[]
}
```

#### Meeting Entity
```typescript
model Meeting {
  id              String        @id @default(cuid())
  name            String
  url             String
  status          MeetingStatus @default(PROCESSING)
  createdAt       DateTime      @default(now())
  updatedAt       DateTime      @updatedAt
  
  // Relations
  createdById     String?
  createdBy       User?         @relation(fields: [createdById], references: [id])
  projectId       String
  project         Project       @relation(fields: [projectId], references: [id])
  issues          Issue[]
  meetingEmbeddings MeetingEmbedding[]
}
```

### 2.2 Vector Embeddings
```typescript
model SourceCodeEmbedding {
  id               String @id @default(cuid())
  summaryEmbedding Unsupported("vector(768)")?
  sourceCode       String
  fileName         String
  summary          String
  projectId        String
  project          Project @relation(fields: [projectId], references: [id])
  
  @@unique([projectId, fileName])
}
```

## 3. API Layer Design

### 3.1 tRPC Router Structure
```typescript
// src/server/api/root.ts
export const appRouter = createTRPCRouter({
  user: userRouter,
  project: projectRouter,
  meeting: meetingRouter,
  github: githubRouter,
  ai: aiRouter,
  stripe: stripeRouter,
});
```

### 3.2 Project Router Implementation
```typescript
export const projectRouter = createTRPCRouter({
  create: protectedProcedure
    .input(z.object({
      name: z.string(),
      githubUrl: z.string().optional(),
    }))
    .mutation(async ({ ctx, input }) => {
      return ctx.db.project.create({
        data: {
          name: input.name,
          githubUrl: input.githubUrl,
          userToProjects: {
            create: {
              userId: ctx.user.id,
            },
          },
        },
      });
    }),

  getById: protectedProcedure
    .input(z.object({ id: z.string() }))
    .query(async ({ ctx, input }) => {
      return ctx.db.project.findUnique({
        where: { id: input.id },
        include: {
          userToProjects: true,
          meetings: true,
          commits: true,
        },
      });
    }),
});
```

## 4. Authentication Implementation

### 4.1 Clerk Integration
```typescript
// src/middleware.ts
import { clerkMiddleware, createRouteMatcher } from '@clerk/nextjs/server';

const isProtectedRoute = createRouteMatcher([
  '/dashboard(.*)',
  '/projects(.*)',
  '/meetings(.*)',
]);

export default clerkMiddleware((auth, req) => {
  if (isProtectedRoute(req)) auth().protect();
});
```

### 4.2 User Synchronization
```typescript
// src/app/sync-user/page.tsx
export default function SyncUser() {
  const { user } = useUser();
  const syncUser = api.user.sync.useMutation();

  useEffect(() => {
    if (user) {
      syncUser.mutate({
        id: user.id,
        emailAddress: user.emailAddresses[0]?.emailAddress,
        firstName: user.firstName,
        lastName: user.lastName,
        imageUrl: user.imageUrl,
      });
    }
  }, [user]);
}
```

## 5. AI Services Integration

### 5.1 OpenAI Integration
```typescript
// src/lib/openai.ts
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: env.OPENAI_API_KEY,
});

export async function generateCodeSummary(code: string) {
  const response = await openai.chat.completions.create({
    model: "gpt-4",
    messages: [
      {
        role: "system",
        content: "Analyze the provided code and generate a concise summary.",
      },
      {
        role: "user",
        content: code,
      },
    ],
    max_tokens: 500,
  });

  return response.choices[0]?.message?.content;
}
```

### 5.2 Google Gemini Integration
```typescript
// src/lib/gemini.ts
import { GoogleGenerativeAI } from '@google/generative-ai';

const genAI = new GoogleGenerativeAI(env.GOOGLE_API_KEY);

export async function analyzeProject(projectData: string) {
  const model = genAI.getGenerativeModel({ model: "gemini-pro" });
  
  const prompt = `Analyze this project data and provide insights: ${projectData}`;
  const result = await model.generateContent(prompt);
  
  return result.response.text();
}
```

### 5.3 AssemblyAI Integration
```typescript
// src/lib/assembly.ts
import { AssemblyAI } from 'assemblyai';

const client = new AssemblyAI({
  apiKey: env.ASSEMBLYAI_API_KEY,
});

export async function transcribeAudio(audioUrl: string) {
  const transcript = await client.transcripts.transcribe({
    audio_url: audioUrl,
    speaker_labels: true,
  });

  return transcript;
}
```

## 6. GitHub Integration

### 6.1 Repository Analysis
```typescript
// src/lib/github.ts
import { Octokit } from 'octokit';

const octokit = new Octokit({
  auth: env.GITHUB_TOKEN,
});

export async function analyzeRepository(repoUrl: string) {
  const [owner, repo] = extractOwnerRepo(repoUrl);
  
  const { data: repoData } = await octokit.rest.repos.get({
    owner,
    repo,
  });

  const { data: commits } = await octokit.rest.repos.listCommits({
    owner,
    repo,
    per_page: 100,
  });

  return {
    repository: repoData,
    commits: commits,
  };
}
```

### 6.2 Code Embedding Generation
```typescript
export async function generateCodeEmbeddings(
  projectId: string,
  files: GitHubFile[]
) {
  for (const file of files) {
    const summary = await generateCodeSummary(file.content);
    const embedding = await generateEmbedding(summary);

    await db.sourceCodeEmbedding.upsert({
      where: {
        projectId_fileName: {
          projectId,
          fileName: file.path,
        },
      },
      update: {
        sourceCode: file.content,
        summary,
        summaryEmbedding: embedding,
      },
      create: {
        projectId,
        fileName: file.path,
        sourceCode: file.content,
        summary,
        summaryEmbedding: embedding,
      },
    });
  }
}
```

## 7. Frontend Components

### 7.1 Dashboard Component
```typescript
// src/app/(protected)/dashboard/page.tsx
export default function DashboardPage() {
  const { project } = useProject();
  
  return (
    <div>
      <div className="flex items-center justify-between">
        <ProjectHeader project={project} />
        <div className="flex items-center gap-4">
          <TeamMembers />
          <InviteButton />
          <ArchiveButton />
        </div>
      </div>
      
      <div className="mt-4 grid grid-cols-1 gap-4 sm:grid-cols-5">
        <AskQuestionCard />
        <MeetingCard />
      </div>
      
      <div className="mt-8">
        <CommitLog />
      </div>
    </div>
  );
}
```

### 7.2 Custom Hooks
```typescript
// src/hooks/use-project.tsx
export default function useProject() {
  const pathname = usePathname();
  const projectId = pathname.split('/')[2];
  
  const { data: project, isLoading } = api.project.getById.useQuery(
    { id: projectId },
    { enabled: !!projectId }
  );

  return { project, isLoading };
}
```

## 8. File Storage & Management

### 8.1 Firebase Storage Integration
```typescript
// src/lib/firebase.ts
import { initializeApp } from 'firebase/app';
import { getStorage, ref, uploadBytes, getDownloadURL } from 'firebase/storage';

const app = initializeApp(firebaseConfig);
const storage = getStorage(app);

export async function uploadFile(file: File, path: string) {
  const storageRef = ref(storage, path);
  const snapshot = await uploadBytes(storageRef, file);
  const downloadURL = await getDownloadURL(snapshot.ref);
  
  return downloadURL;
}
```

## 9. Payment Processing

### 9.1 Stripe Integration
```typescript
// src/lib/stripe.ts
import Stripe from 'stripe';

const stripe = new Stripe(env.STRIPE_SECRET_KEY);

export async function createCheckoutSession(
  userId: string,
  credits: number
) {
  const session = await stripe.checkout.sessions.create({
    payment_method_types: ['card'],
    line_items: [
      {
        price_data: {
          currency: 'usd',
          product_data: {
            name: `${credits} Credits`,
          },
          unit_amount: credits * 2, // $0.02 per credit
        },
        quantity: 1,
      },
    ],
    mode: 'payment',
    success_url: `${env.NEXTAUTH_URL}/dashboard?success=true`,
    cancel_url: `${env.NEXTAUTH_URL}/dashboard?canceled=true`,
    metadata: {
      userId,
      credits: credits.toString(),
    },
  });

  return session;
}
```

## 10. Deployment Configuration

### 10.1 Docker Configuration
```dockerfile
# Dockerfile
FROM node:18-alpine AS base

FROM base AS deps
WORKDIR /app
COPY package.json bun.lockb ./
RUN npm install -g bun && bun install --frozen-lockfile

FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static

EXPOSE 3000
CMD ["node", "server.js"]
```

### 10.2 Fly.io Configuration
```toml
# fly.toml
app = "dionysus2"
primary_region = "iad"

[build]

[env]
  NODE_ENV = "production"

[http_service]
  internal_port = 3000
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true

[[vm]]
  cpu_kind = "shared"
  cpus = 1
  memory_mb = 1024
```

## 11. Environment Configuration

### 11.1 Environment Variables
```bash
# .env.example
DATABASE_URL="postgresql://..."
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=""
CLERK_SECRET_KEY=""
OPENAI_API_KEY=""
GOOGLE_API_KEY=""
ASSEMBLYAI_API_KEY=""
GITHUB_TOKEN=""
STRIPE_SECRET_KEY=""
FIREBASE_CONFIG=""
```

## 12. Performance Optimizations

### 12.1 Database Optimizations
- Connection pooling with Prisma
- Indexed queries on frequently accessed fields
- Efficient pagination for large datasets
- Vector similarity search optimization

### 12.2 Frontend Optimizations
- Code splitting with dynamic imports
- Image optimization with Next.js Image component
- Lazy loading for non-critical components
- Memoization of expensive computations