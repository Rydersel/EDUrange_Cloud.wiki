## Flag Generation

Our system generates unique flags for each challenge instance using a seed-based methodology. This ensures that each participant receives a distinct flag, enhancing the challenge's security and integrity. Upon challenge initiation, a unique seed is generated and used in a deterministic function to produce the flag. This scalable approach allows for secure, personalized challenge experiences.

### Example Code Snippet:

```python
import hashlib

def generate_flag(seed):
    # Example using SHA-256 hash of the seed to generate a flag
    return hashlib.sha256(seed.encode()).hexdigest()
```
### Diagram:

![Key Gen Diagram](https://github.com/Rydersel/EDURANGE_CTF_Module/blob/master/assets/Key-Generation-Diagram.png)
