+++
title = "Can a zero-knowledge proof show a recording is not a deepfake? Only if the camera signed it first"
description = "ZK proofs can show that a signed recording was only cropped, trimmed or re-encoded, without revealing the original. They cannot tell real from fake on their own. What exists in 2026, and what happened when I put an audio fingerprint into a zkVM on a laptop"
date = "2026-12-18T18:00:00+01:00"
menu = ""
draft = false
featured = false
share = true
comments = true
slug = "zk-proofs-deepfake-provenance"
author = "Milorad Bozic"
tags = ["zero-knowledge", "c2pa", "deepfakes", "provenance", "audio", "sp1"]

+++

Can a zero-knowledge proof show that a video or an audio recording is not a deepfake? Not by looking at it. A proof
cannot tell a real face from a generated one. What it can do is narrower. If a camera or a recorder signed the file
when it was captured, a ZK proof can show that the published version came from that signed original through allowed
edits only. It can do that without showing anyone the original.

This post is about that narrower claim: why it is needed, what researchers have built, and what happened when I tried
a small version of it on audio from my own music. Short version: the published prototypes report working proofs
(I reproduced none of them), my laptop could not produce a single proof, and in my own use case a timestamp would do
most of the work.

If zero-knowledge proofs are new to you, [five small puzzles](/blog/zero-knowledge-proofs-five-puzzles/) explain the
idea without any math.

## Why detection is not enough

A 2025 benchmark, Deepfake-Eval-2024 ([arXiv 2503.02857](https://arxiv.org/abs/2503.02857)), tested models trained
to spot fakes on deepfakes that circulated in 2024, collected from 88 websites in 52 languages. Against those, the
AUC (area under the ROC curve, the usual detector score) of open-source state-of-the-art detectors dropped by 50% for
video, 48% for audio and 45% for images, compared with older academic benchmarks.

Zhao et al. ([NeurIPS 2024, arXiv 2306.01953](https://arxiv.org/abs/2306.01953)) showed that "regeneration" attacks
remove pixel-level invisible watermarks from generated content. The attack adds noise to the image and rebuilds it
with a generative model.

## Signing at capture, and why edits break it

[C2PA](https://c2pa.org/) takes the other direction: it records where real content came from. It is an open
standard for recording "the origin and edits of digital content". Its steering
committee includes Adobe, Google, Microsoft, OpenAI, Sony and others. The idea is that the device signs the file at
the moment of capture.

Some devices already do this:

- The Leica M11-P (announced October 2023, $9,195 at launch according to
  [IEEE Spectrum](https://spectrum.ieee.org/leica-camera-content-credentials)) was marketed as the first camera with
  Content Credentials built in ([Adobe](https://blog.adobe.com/en/publish/2023/10/26/leica-launches-world-first-camera-with-content-credentials-built-in)).
- The Google Pixel 10 signs JPEG photos from Pixel Camera, with keys in the Titan M2 chip
  ([Google, 2025-09-10](https://blog.google/security/pixel-android-trusted-images-c2pa-content-credentials/)).
  The post does not mention video.
- Sony added C2PA signing for video on the Alpha 1 II, Alpha 9 III, FX3, FX30 and PXW-Z300 on 2025-10-30. It needs
  a one-year signature license on the camera
  ([PetaPixel](https://petapixel.com/2025/10/30/sony-is-the-first-camera-company-to-verify-authenticity-of-video-content)).

A news video is cut, cropped, color-graded and re-encoded before it is published.
A signature covers exact bytes, so after any edit the camera's signature no longer matches the file. C2PA's answer
is that the editing tool adds its own signed record of the edit. Google Photos does this for edits of Pixel photos.
That works, but now you trust the editing software as much as the camera.

## What ZK adds, and when you need it

A zero-knowledge proof lets someone show that a computation was done correctly without revealing its private
inputs. For media the statement is roughly this. Here is an original with a valid camera signature.
These are the edits I applied, and they are on the allowed list. The result is this published file. The verifier checks the proof and
the camera's public key. They never see the original. That matters when the crop removed a bystander's face or a
source's location.

I do not think ZK is always needed. If one trusted party can look at the original, a signature, a hash and a
timestamp are enough. ZK earns its cost when there is no party everyone trusts, when many strangers need to verify,
or when the original must never be shown to anyone.

## What exists today

None of this is my idea. PhotoProof
([Naveh and Tromer, IEEE S&P 2016](https://cs-people.bu.edu/tromer/photoproof)) proposed carrying a proof with
each edited image that the transformation was permissible, in zero knowledge. Here is what came after. I read the
abstracts, project pages and READMEs below. The full papers were not accessible to my tools, so hardware details
that only appear in the paper bodies are missing.

| work | media | reported result | conditions |
|---|---|---|---|
| [VerITAS](https://eprint.iacr.org/2024/1066) (Datta, Chen, Boneh) | photo, C2PA | 30 MP, 90 MB image: just over 13 min (~$0.54) with a camera-grade signer, just over 3 min (~$0.13) with a stronger one; verify < 1 s | on AWS; instance type not in the abstract |
| [HyperVerITAS](https://www.petsymposium.org/popets/2026/popets-2026-0036.php) (PETS 2026) | photo | 33 MP in 6.6 min using 27 GB RAM | Apple M3, 36 GB; crop and grayscale; [code public](https://github.com/glgreiner/HyperVerITAS/tree/915c48a29252067121832ea9c51fdaff5ec9a961) |
| [VIMz](https://eprint.iacr.org/2024/1063) (PETS 2025) | photo, chain of edits | 8K (33 MP) at 10 GB peak memory; proofs < 11 KB; verify < 1 s | [code public](https://github.com/zero-savvy/vimz); README: HD proving 187 s to 614 s per edit on a mid-range Core i5 laptop |
| [Eva](https://eprint.iacr.org/2024/1436) (IEEE S&P 2025) | H.264 video | 2-minute 1280x720 video at 30 fps in about 2.4 hours; 448 B proof | "consumer-grade hardware" with GPU acceleration; no public code found |
| [Proven-view](https://eprint.iacr.org/2025/1528) (TCHES 2026) | video stream | a Raspberry Pi Zero signs only a hash chain; a mid-range laptop proves that a vector commitment (a short fingerprint of the whole stream that lets you later reveal parts of it) over 30 minutes of video matches that chain in about 2 min; ~10 KB proof, sub-second verify | a commitment for trimming, not a general edit proof: it proves the commitment construction, and trimming is done by partial disclosure; [code public](https://github.com/zero-savvy/proven-view) |
| [zk-Cinema](https://eprint.iacr.org/2026/1598) (Frolov et al., 2026) | video, C2PA | abstract claims "competitive performance and scale relative to prior work" | no numbers in the abstract |
| [PPAAS](https://eprint.iacr.org/2026/1308) (2026) | audio | removing 2^14 samples from a 2^19-sample recording: 398x faster proving and over 1600x less prover memory than a general-purpose ZK proof system as the baseline | relative numbers only in the abstract |
| [ZK-JPEG](https://eprint.iacr.org/2026/2039) (SCN 2026) | photo | proves correct JPEG compression of a committed secret input, with edits folded in | no numbers in the abstract |

*Each row is the authors' own claim from the linked page. None of it was reproduced by me.*

Do not compare the rows with each other. Each one uses a different machine, a different input size and a different
kind of edit, so a faster number in one row does not mean a faster system.

Two more caveats from reading these side by side. First, the HyperVerITAS authors write that VerITAS "suffers from
high memory overhead (up to 120 GB)" and that on their Apple M3 with 36 GB it "fails to scale beyond 4 MP". VerITAS
reports its 30 MP result on AWS, so this is not a contradiction, but memory is clearly what limits it. Second, the ZK-JPEG authors
note that earlier edit proofs "do not survive lossy encoding such as the JPEG format". Eva and ZK-JPEG
target the codec directly for that reason.

For audio there is also [zkSampler](https://ethglobal.com/showcase/zksampler-z5aeb), a project that won first place
in the ZK track at ETHGlobal Trifecta. It proves that a clip came from a signed original sample through pitch shift,
time stretch or reverse. The transforms run in Rust inside the SP1 zkVM (a zero-knowledge virtual machine, which proves that a normal program ran correctly), with the DSP rewritten in integer math.
The result is wrapped in a small Groth16 proof (a compact proof format that is cheap to verify, including on a
blockchain) that is verified on-chain. That is the same approach I took below, and they did it first. Its page reports
no performance numbers.

## My experiment: proving a fingerprint of an unreleased track

I produce electronic music. A practical worry for producers is an unreleased track played in a DJ set,
recorded on someone's phone, and then claimed by someone else. I wanted to see if I could prove "the track in that
recording is mine" without releasing the track.

The plan had three parts. First, before giving the track to anyone, timestamp a hash of the track and its audio
fingerprint. Second, show that the fingerprint of the phone recording matches mine. Third, a ZK proof that my
fingerprint was honestly computed from the track with that hash, so I never have to hand over the audio.

I tested part two (the fingerprint match) and built part three as a zkVM program, which I could run but not prove on
my laptop. Part one is a standard timestamp (OpenTimestamps) and I did not run it for
this post.

I built it with Claude Code. The design, the tests and the conclusions are mine.

### The fingerprint, and whether it survives a club

The fingerprint follows Haitsma and Kalker, rewritten with integer-only math so it can run inside a zkVM. Audio is
resampled to 5512 Hz mono. Each frame is 2048 samples, frames start every 256 samples, and each frame gives 32 bits
from the energy differences between 33 frequency bands from 300 Hz to 2000 Hz. Two fingerprints are compared by bit
error rate (BER). Below 0.35 counts as a match, the threshold from the original paper. Unrelated audio lands near 0.5.

I cut a 20 s excerpt from 120 s into one of my unreleased tracks, degraded it with ffmpeg, and searched for it in
the fingerprint of the whole 371 s track. The search also tries pitch and tempo corrections from -8% to +8% in 0.4%
steps, to undo a DJ's pitch fader. That search runs on the verifier's side, outside any proof.

| degradation | BER without search | BER with search | result |
|---|---|---|---|
| clean | 0.078 | 0.078 | match |
| MP3 128 kbit/s | 0.094 | 0.094 | match |
| DJ EQ (+8 dB at 100 Hz, -8 dB above 4 kHz, low-pass 5 kHz) | 0.205 | 0.205 | match |
| crowd noise (synthetic pink noise) | 0.104 | 0.104 | match |
| static 50/50 mix with another of my tracks | 0.223 | 0.223 | match |
| room echo (60 ms and 130 ms taps) | 0.210 | 0.210 | match |
| pitch +0.5% (speed and pitch together, like a DJ player's pitch fader) | 0.211 | 0.068 | match |
| pitch +2% | 0.461 | 0.089 | match |
| pitch +6% | 0.477 | 0.091 | match |
| keylock (tempo +2%, pitch unchanged) | 0.426 | 0.145 | match |
| simulated phone in a club (EQ, echo, noise, MP3 96k) | 0.202 | 0.202 | match |
| a different track (negative control) | 0.477 | 0.474 | no match, correct |

*BER of a 20 s excerpt against the full track. Lower is closer. Match threshold 0.35. Every match was found at the
correct position, 120.0 s.*

The clean excerpt is 0.078 and not 0 because 120 s falls three quarters of the way between two frame starts.
An excerpt from 30 s, which lines up almost exactly, gives 0.048. Without the pitch search, +2% and more fails.
My earlier notes had 0.164 for keylock. That run used a version of the tempo search with the hop correction
inverted, which still found the track but less precisely. The current code gives 0.145, and that is what I report.

The negative control is the same other track whose excerpt I used in the 50/50 mix, played alone. The pitch and
tempo search gives it 80 extra tries (40 pitch and 40 tempo variants), which is why its BER drops slightly from
0.477 to 0.474.

### Inside SP1: cycles yes, proof no

The fingerprint code runs inside [SP1](https://docs.succinct.xyz/) 6.10, a zkVM that proves the execution of Rust
programs. The private input is the audio. The public output is a SHA-256 of the audio and the fingerprint. For every
execution run below, the host checks that the zkVM output is byte for byte the same as the native one, and it was.

| audio | zkVM cycles |
|---|---|
| 2 s | 31,236,797 |
| 10 s | 138,508,105 |
| 60 s | 809,535,242 |

*Execution only, no proof. The whole 371 s track would be about 5 billion cycles. That is an extrapolation from the
60 s run, not a measurement.*

Cycles grow almost linearly, with a fixed setup cost of a few million cycles on top. Executing 2 s of audio took
2.7 s. That number is misleading on its own, because the whole process took 2 min 40 s and peaked at 7.1 GB of
RAM, mostly while the SDK set up the CPU prover.

Then I asked for a real proof of those 2 seconds. The laptop is a ThinkPad T14 with an 8-thread i7-1185G7 and
30 GB of RAM, of which 18 to 24 GB was free because other programs were open. The GPU is a 2 GB MX450 and was not
used. I ran the prover under a hard memory cap with no swap.

| run | memory cap | SP1 settings | killed after |
|---|---|---|---|
| 1 | 14 GB | defaults | 5 min 24 s |
| 2 | 14 GB | 1 core worker, 2 recursion workers, smaller shards (2^21) | 4 min 33 s |
| 3 | 20 GB | every worker pool at 1, shards of 2^20 | 4 min 49 s |

*SP1 6.10 CPU prover, Core proof mode, 2 s of audio. A shard is the chunk of the execution trace that the prover
proves at a time; 2^21 means about two million rows. All three were killed by the kernel for running out of memory,
about 3 minutes after proof generation started.*

Shrinking the workers and the shards in runs 2 and 3 did not help.

Core mode is only the first stage. A proof small enough to share needs further compress and Groth16 wrap steps on
top of it, so even a successful run here would not have been the final proof.

An earlier attempt on 10 s, with the full 30 GB machine shared with other open programs, was also killed for lack
of RAM before it printed anything after loading the audio. My guess is that the prover has a large fixed memory cost that does not depend on how much audio there is,
but I did not measure that separately. Succinct's
[hardware page](https://docs.succinct.xyz/docs/sp1/getting-started/hardware-requirements) asks for "16GB+, more if
you have more cores" for this kind of local CPU proving. My 20 GB cap on 8 threads is above that minimum, and it was
still not enough for this guest.
This says something about my laptop, not about SP1 on proper hardware. I did not try a bigger machine or Succinct's
paid prover network.

So I have no proving time, no proof size and no verification time. I also tried to run the VIMz image demo for
comparison. At commit 7d48d5c (27 June 2025, master) its circuits are fixed to 1280x720. I stopped before compiling
them. The compile needs an npm install and the repo's build script, which run third-party code. My agent's permission check blocked both, and I did not override it for this post.
The Python input generator also imports tkinter, a system package that needs sudo here.

## What I concluded about my own case

For "the unreleased track in this set is mine", a timestamped hash and fingerprint would do almost all the work. The
fingerprint would show the recording contains my track. The timestamp would show I had it first. The ZK proof would only
spare me from privately showing the track to whoever checks the claim. That is a real benefit, but a small one when
the checker is a single label or a collecting society that I could just send the file to.

ZK would matter more if many strangers had to verify the claim, or if the track must never leave my machine.
That is closer to what the papers above target: VIMz keeps the original signer and editors anonymous, and PPAAS
hides which device made a recording.

## What a proof does not solve

- **A proof checks only what the rules say.** If "color grading" is an allowed edit, a proof will happily
  confirm a grade that changes the meaning of a scene. The allowed list is a policy decision, not math.
- **The capture device has to be trusted.** In September 2025 a researcher found a firmware flaw in the Nikon Z6 III
  that let the camera sign an imported AI-generated image. Nikon suspended the service and revoked all the C2PA
  certificates it had issued
  ([Digital Camera World](https://www.digitalcameraworld.com/photography/photojournalism/nikon-revokes-all-c2pa-image-authenticity-certificates-after-major-vulnerability-exposed)).
  A ZK proof on top of a wrongly signed file proves nothing useful.
- **Time comes from timestamps, not from ZK.** In my design the proof says nothing about when. The date is the
  timestamp's job.
- **My proof would bind a derivative.** It hashes the 5512 Hz mono version, not the master. Linking the two relies
  on a public ffmpeg step outside the proof.

## Limits

The weakest part is the ZK half: I never produced a proof. Everything I can say about proving cost on audio comes
from cycle counts and from other people's papers.

The fingerprint test is small. One reference track, one excerpt position, 20 s queries only. One negative control,
so there is no false-positive rate, and the 0.35 threshold is from the original paper, not calibrated on my
data. Every degradation is a synthetic ffmpeg filter, the transition is a static average rather than a real
crossfade, and the pitch search stops at ±8%, while DJ players allow wider ranges. I also used a 256-sample hop instead of the
paper's 64 to save cycles and did not measure what that costs in robustness.

The prior-work table comes from abstracts, project pages and READMEs read in December 2026, not from the full
papers. All numbers there are the authors' claims under their conditions.

Every measurement here was made on one laptop in December 2026. The cycle counts and prove attempts use SP1 6.10;
the fingerprint matching runs natively.
