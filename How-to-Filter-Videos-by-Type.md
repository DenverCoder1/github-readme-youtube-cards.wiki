### 1. Using a Playlist ID

To display specific videos on your profile instead of all channel videos, use a `playlist_id`:

```yaml
    steps:
      - uses: DenverCoder1/github-readme-youtube-cards@main
        with:
          playlist_id: PL9YUC9AZJGFFAErr_ZdK2FV7sklMm2K0J
```

### 2. Automatic Playlist IDs

YouTube provides automatic playlist IDs for channels that match certain filters. Examples include:

#### Long-Form Videos Only

Replace the "UC" at the start of your channel ID with "UULF".  
*Example: `UCipSxT7a3rn81vGLw9lqRkg` becomes `UULFipSxT7a3rn81vGLw9lqRkg`.*

#### Short Videos Only

Replace the "UC" with "UUSH".  
*Example: `UCipSxT7a3rn81vGLw9lqRkg` becomes `UUSHipSxT7a3rn81vGLw9lqRkg`.*

#### Most Popular Videos

Replace the "UC" with "UULP".  
*Example: `UCipSxT7a3rn81vGLw9lqRkg` becomes `UULPipSxT7a3rn81vGLw9lqRkg`.*

#### Live Streams Only

Replace the "UC" with "UULV".  
*Example: `UCipSxT7a3rn81vGLw9lqRkg` becomes `UULVipSxT7a3rn81vGLw9lqRkg`.*

For more filters, see [this StackOverflow answer by coco0419](https://stackoverflow.com/a/76602819/11608064).

> [!NOTE]  
> Make sure that when using the automatic playlist ID in your workflow, you use the `playlist_id` input and not `channel_id`.
