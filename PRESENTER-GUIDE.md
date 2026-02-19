# Presenter's Guide

Tips and best practices for delivering the AKS beginner course demos.

## Pre-Demo Preparation

### 1-2 Days Before

- [ ] Create AKS cluster following [SETUP.md](SETUP.md)
- [ ] Verify cluster is working: `kubectl get nodes`
- [ ] Install NGINX Ingress Controller for Demo #2
- [ ] Test all demo commands in sequence
- [ ] Prepare any slides or diagrams
- [ ] Set up screen recording (optional but recommended)

### 1 Hour Before

- [ ] Open all necessary terminal windows
- [ ] Set larger terminal font (18-24pt for visibility)
- [ ] Clear terminal history: `clear`
- [ ] Set helpful aliases from [KUBECTL-REFERENCE.md](KUBECTL-REFERENCE.md)
- [ ] Test internet connection and Azure connectivity
- [ ] Have Azure Portal open in browser (for visual demonstrations)
- [ ] Open demo-script.md files in separate windows for reference

### Terminal Setup

**Recommended setup:**
- **Terminal 1**: Main demo commands
- **Terminal 2**: Watch pods (`kubectl get pods -w`)
- **Terminal 3**: Additional commands (describe, logs, etc.)
- **Browser**: Azure Portal + application URLs

**iTerm2/Terminal settings:**
- Font size: 18-24pt
- Color scheme: High contrast (Solarized Dark, Dracula)
- Window size: Full screen or large enough for audience
- Consider using `tmux` or terminal tabs for organization

---

## Demo #1: Deploy, Expose & Scale

### Timing Breakdown (20 minutes total)

| Section | Duration | Critical? |
|---------|----------|-----------|
| Intro & namespace creation | 2 mins | ✅ Yes |
| Deploy application | 5 mins | ✅ Yes |
| Explore hierarchy | 3 mins | ✅ Yes |
| Expose via LoadBalancer | 4 mins | ✅ Yes |
| Manual scaling | 4 mins | ✅ Yes |
| HPA (optional) | 2+ mins | ⚠️ If time |

### Key Teaching Points

1. **Namespaces**: Emphasize organization and isolation
2. **Deployments**: Declarative, desired state
3. **Hierarchy**: Deployment → ReplicaSet → Pods (draw this!)
4. **Services**: Stable networking, load balancing
5. **Scaling**: Both manual and automatic options

### Common Pitfalls

**Pitfall**: LoadBalancer takes too long to get External IP
- **Solution**: Have backup demo with port-forward
- **Alternative**: Use pre-created LoadBalancer

**Pitfall**: Losing place in commands
- **Solution**: Have commands in a text file to copy-paste
- **Better**: Use demo scripts with `# comments` explaining each step

**Pitfall**: Too much typing, errors
- **Solution**: Pre-create YAML files (already done!)
- **Tip**: Use tab completion aggressively

### Engagement Tips

- **Ask questions**: "What do you think will happen when...?"
- **Make predictions**: "Let's watch the pods being created..."
- **Show failures**: Intentionally scale down to 0, then back up
- **Compare to other systems**: "In VMs, you'd need to..."

### Quick Recovery

If something goes wrong:
```bash
# Nuclear option - delete and restart
kubectl delete namespace demo-app
kubectl apply -f demo1-deploy-expose-scale/

# Check troubleshooting guide for specific issues
```

---

## Demo #2: Ingress + Rolling Update

### Timing Breakdown (15 minutes total)

| Section | Duration | Critical? |
|---------|----------|-----------|
| Deploy v1 + Service | 3 mins | ✅ Yes |
| Configure Ingress | 4 mins | ✅ Yes |
| Rolling update to v2 | 6 mins | ✅ Yes |
| Rollback demo | 2 mins | ⚠️ If time |

### Key Teaching Points

1. **Ingress**: One LoadBalancer, many apps
2. **Ingress Controller**: Does the actual work
3. **Ingress Resource**: Defines routing rules
4. **Rolling Updates**: Gradual, zero-downtime
5. **Readiness Probes**: Critical for safe updates

### The "Wow" Moment

The rolling update visualization is the highlight of this demo!

**Setup for maximum impact:**

1. **Before applying v2**, set up multiple terminals:
   - Terminal 1: Apply the update
   - Terminal 2: Watch pods (`kubectl get pods -w`)
   - Terminal 3: Watch rollout status
   - Terminal 4: Continuous curl loop

2. **Explain what to watch for**:
   - New pods being created
   - New pods becoming Ready
   - Old pods being terminated
   - No failed requests in curl loop

3. **Apply the update and narrate**:
   - "See here, a new pod is being created..."
   - "Notice it's not receiving traffic yet..."
   - "Now it's ready, and an old pod is terminating..."
   - "The continuous requests never failed!"

### Pro Tips

**Use tmux or split terminals**: Show everything at once

**Terminal layout example:**
```
┌──────────────────┬──────────────────┐
│  Main commands   │  Watch pods      │
│                  │                  │
├──────────────────┼──────────────────┤
│  Rollout status  │  Curl loop       │
│                  │                  │
└──────────────────┴──────────────────┘
```

**Color coding**: Use different terminal colors for different purposes

**Slow down**: The update happens fast, pause and explain each stage

### Common Pitfalls

**Pitfall**: Update happens too fast to see
- **Solution**: Increase replica count to 5-6
- **Solution**: Add sleep to readiness probe to slow it down

**Pitfall**: Curl requests fail during update
- **Solution**: Check readiness probes are configured
- **Prevention**: Test rolling update before demo

**Pitfall**: Can't see all terminals
- **Solution**: Practice screen layout beforehand
- **Alternative**: Record video of "perfect run" as backup

### Backup Plans

If rolling update doesn't show well:
1. Show the recorded perfect run
2. Explain the concept with slides/diagrams
3. Show the ReplicaSets and describe what happened

---

## General Presentation Tips

### Communication

**Do:**
- ✅ Explain what you're doing before typing
- ✅ Read command output aloud
- ✅ Pause for questions regularly
- ✅ Admit when something unexpected happens
- ✅ Use analogies (Deployment = recipe, Pod = meal)

**Don't:**
- ❌ Type silently for long periods
- ❌ Rush through errors
- ❌ Say "this should work..." (it undermines confidence)
- ❌ Go too fast for note-taking

### Pacing

- **Speak slower than normal**: You know this material, they're learning
- **Pause after key points**: Let information sink in
- **Check understanding**: "Does that make sense?"
- **Repeat important concepts**: People need to hear things multiple times

### Handling Questions

**During demo:**
- Quick questions: Answer immediately
- Complex questions: "Great question, let me note that for after the demo"
- Off-topic: "That's related to [topic], we'll cover it in section X"

**After demo:**
- Always leave 5 minutes for Q&A
- If you don't know: "I don't know, but let's look it up together"

### Technical Difficulties

**Screen sharing issues:**
- Have phone number to call in
- Test screen share 15 minutes early
- Have co-presenter ready to take overshare

**Demo failures:**
- Stay calm
- Use troubleshooting guide
- Have backup recording
- Explain what *should* happen

**Network issues:**
- Have mobile hotspot ready
- Pre-record critical demos
- Have screenshots of expected output

---

## Customization Ideas

### Difficulty Level

**For beginners:**
- Focus on concepts over commands
- More explanations, fewer commands
- Skip optional sections

**For intermediate:**
- Move faster through basics
- Include all optional content
- Add Q&A during demo

**For advanced:**
- Skip basics
- Add advanced topics (network policies, RBAC, etc.)
- Make it interactive (have them type along)

### Time Adjustments

**If short on time:**
- Skip HPA in Demo #1
- Skip rollback in Demo #2
- Reduce replica counts (faster operations)

**If extra time:**
- Add HorizontalPodAutoscaler deep dive
- Demonstrate Canary deployments
- Explore StatefulSets
- Configure custom domain with TLS

### Industry-Specific Examples

**E-commerce:**
- "This is like your product catalog service..."
- Scale for Black Friday traffic

**Financial services:**
- "Zero downtime is critical for payment processing..."
- Emphasize security and compliance

**Media:**
- "Like Netflix scaling for new season releases..."
- Highlight global scale

---

## Post-Demo Follow-Up

### Cleanup

```bash
# Delete demo namespaces
kubectl delete namespace demo-app
kubectl delete namespace demo-ingress

# Optional: Delete ingress controller (if needed)
helm uninstall ingress-nginx -n ingress-nginx
kubectl delete namespace ingress-nginx

# Optional: Stop cluster to save costs
az aks stop --resource-group <rg> --name <cluster>
```

### Provide Resources

Share with participants:
- GitHub repo with all demo files
- [KUBECTL-REFERENCE.md](KUBECTL-REFERENCE.md) for commands
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for common issues
- Links to official documentation

### Feedback Collection

- Survey or feedback form
- What worked well?
- What was confusing?
- What should be expanded/reduced?

---

## Rehearsal Checklist

Practice the demo at least twice before presenting!

### Rehearsal #1: Learn the Flow
- [ ] Follow demo-script.md exactly
- [ ] Time each section
- [ ] Identify what can be skipped if short on time
- [ ] Note any confusing parts

### Rehearsal #2: Delivery Practice
- [ ] Practice explaining while typing
- [ ] Add your own examples and analogies
- [ ] Practice recovering from common errors
- [ ] Record yourself (if possible)

### Final Check
- [ ] Can complete in allotted time with buffer
- [ ] All commands work successfully
- [ ] Terminal setup is ready
- [ ] Backup plans prepared
- [ ] You feel confident!

---

## Quick Reference: Oh No! Panic Commands

```bash
# Quick cluster check
kubectl get nodes
kubectl get pods --all-namespaces

# Restart a failed deployment
kubectl rollout restart deployment/<name> -n <namespace>

# Delete and recreate namespace
kubectl delete namespace <name>
kubectl apply -f <folder>/namespace.yaml

# Check what's wrong
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace>

# Port forward if LoadBalancer/Ingress fails
kubectl port-forward service/<svc-name> 8080:80 -n <namespace>
# Then use localhost:8080 for demo
```

---

## Remember

- **Breathe**: You know this material
- **Engage**: Make it interactive and fun
- **Adapt**: Adjust pace based on audience
- **Learn**: Every demo makes you better
- **Enjoy**: Share your passion for Kubernetes!

Good luck with your demo! 🚀
