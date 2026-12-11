# 🔎 L4 AI 세션 실행 궤적 아카이브 (`trajectories/`)

Antigravity 및 Claude Code 주 세션의 **사용자 입력 · 에이전트가 출력한 프롬프트/응답 전문 · 도구 호출 및 실행 결과**를
시간순으로 영구 보존(Append-only)하고 공개 안전 정화(Redaction)하여 제공하는 `L4 · Execution Trace` 아카이브입니다.

- **최종 갱신**: `2026-12-11 16:00:22`
- **총 보존 세션 수**: **63개** (Antigravity: `45개` / Claude Code: `18개`)
- **총 기록 스텝**: **62,297건** (에이전트 응답·생성 프롬프트 `5,158건` / 도구 호출 `26,897회`)
- **상위 아카이브**: [`central-docs` 루트](../README.md) · [`PROMPT_HIERARCHY.md`](../PROMPT_HIERARCHY.md) · [`prompts/README.md`](../prompts/README.md)

---

## 📋 전체 세션 목록 (최신 활동순)

| 최근 시각 | 도구 | 저장소 버킷 | 세션 ID | 사용자 | 응답·프롬프트 | 도구 호출 | 대본 (400KB 분할) | JSONL |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | :--- | :--- |
| `2026-12-11 15:59` | `Antigravity CLI` | `_global` | `3e8b2b09` | 56 | **112** | 843 | [열기 (Part 1/3)](./sessions/antigravity/2026-12-10_3e8b2b09-part1.md) | [JSONL](./data/3e8b2b09-36cc-443c-93b1-4c9e5a82ffa8.jsonl) (1.5 MB) |
| `2026-12-11 15:59` | `Antigravity CLI` | `github-gardenning` | `43a08e20` | 7 | **7** | 146 | [열기 (단일)](./sessions/antigravity/2026-12-11_43a08e20.md) | [JSONL](./data/43a08e20-ecb6-4972-88c8-ee9498e78cc2.jsonl) (218.7 KB) |
| `2026-12-11 15:26` | `Claude Code` | `coralstay-software-factory/claude-code-agile-hooks` | `69deb7c6` | 180 | **1,397** | 1,813 | [열기 (Part 1/9)](./sessions/claude/2026-11-17_69deb7c6-part1.md) | [JSONL](./data/69deb7c6-da2d-47a4-869b-e47cca0c76b5.jsonl) (4.7 MB) |
| `2026-12-11 15:26` | `Claude Code` | `toy-project/react-next-spring-postgresql-terraform-aws` | `3e85207d` | 58 | **327** | 531 | [열기 (Part 1/3)](./sessions/claude/2026-11-17_3e85207d-part1.md) | [JSONL](./data/3e85207d-c87c-4c4d-9eab-60db48cfb6f9.jsonl) (1.4 MB) |
| `2026-12-10 21:34` | `Antigravity CLI` | `_global` | `4e70170e` | 28 | **89** | 857 | [열기 (Part 1/4)](./sessions/antigravity/2026-12-09_4e70170e-part1.md) | [JSONL](./data/4e70170e-cd6d-4907-a37c-7ee75f957c24.jsonl) (1.6 MB) |
| `2026-12-10 16:31` | `Antigravity CLI` | `github-gardenning` | `acb4a18e` | 110 | **164** | 1,589 | [열기 (Part 1/6)](./sessions/antigravity/2026-11-05_acb4a18e-part1.md) | [JSONL](./data/acb4a18e-9233-4ccc-8397-1d48a31f7df9.jsonl) (3.2 MB) |
| `2026-12-10 16:09` | `Antigravity CLI` | `dev-tools/ebpf-wire-to-code-tracer` | `146f4985` | 66 | **265** | 2,919 | [열기 (Part 1/8)](./sessions/antigravity/2026-11-04_146f4985-part1.md) | [JSONL](./data/146f4985-d8df-4e02-97ec-0ce0d74ab165.jsonl) (4.7 MB) |
| `2026-12-10 13:32` | `Antigravity CLI` | `_global` | `4568bb90` | 7 | **11** | 128 | [열기 (단일)](./sessions/antigravity/2026-12-10_4568bb90.md) | [JSONL](./data/4568bb90-6018-46ac-93a8-e6acbc1e0dd3.jsonl) (176.3 KB) |
| `2026-12-08 19:08` | `Antigravity CLI` | `freeride/handcrafted-python` | `d7d7085d` | 231 | **370** | 4,260 | [열기 (Part 1/14)](./sessions/antigravity/2026-10-30_d7d7085d-part1.md) | [JSONL](./data/d7d7085d-2361-43d5-be03-2844675c99ac.jsonl) (7.8 MB) |
| `2026-12-08 18:34` | `Antigravity CLI` | `github-gardenning` | `395a182f` | 76 | **94** | 1,078 | [열기 (Part 1/4)](./sessions/antigravity/2026-11-30_395a182f-part1.md) | [JSONL](./data/395a182f-5a4e-495b-86d0-afdcefd4a5c6.jsonl) (1.8 MB) |
| `2026-11-30 09:42` | `Antigravity CLI` | `github-gardenning` | `2d1fbb2f` | 24 | **30** | 500 | [열기 (Part 1/2)](./sessions/antigravity/2026-11-22_2d1fbb2f-part1.md) | [JSONL](./data/2d1fbb2f-0091-45c8-9240-c8c5e0cc62b3.jsonl) (851.8 KB) |
| `2026-11-29 19:04` | `Claude Code` | `freeride/handcrafted-python` | `a5645386` | 21 | **46** | 69 | [열기 (단일)](./sessions/claude/2026-11-26_a5645386.md) | [JSONL](./data/a5645386-7d9e-405f-8ca5-e96f666b6b8d.jsonl) (239.5 KB) |
| `2026-11-22 19:45` | `Claude Code` | `_global` | `68e4a4a2` | 1 | **1** | 0 | [열기 (단일)](./sessions/claude/2026-11-22_68e4a4a2.md) | [JSONL](./data/68e4a4a2-ff1d-4719-96c5-339e8dff443f.jsonl) (1.0 KB) |
| `2026-11-22 19:37` | `Claude Code` | `_global` | `24caeca1` | 1 | **1** | 0 | [열기 (단일)](./sessions/claude/2026-11-22_24caeca1.md) | [JSONL](./data/24caeca1-25b2-4ae0-a41d-a58d81572d9f.jsonl) (1.4 KB) |
| `2026-11-17 23:23` | `Claude Code` | `_global` | `fb0ef0be` | 1 | **2** | 3 | [열기 (단일)](./sessions/claude/2026-11-17_fb0ef0be.md) | [JSONL](./data/fb0ef0be-34a5-4bb5-849e-3ede7e58bd3f.jsonl) (8.3 KB) |
| `2026-11-16 18:18` | `Claude Code` | `dev-tools/source-header` | `41fe8e1b` | 138 | **454** | 708 | [열기 (Part 1/4)](./sessions/claude/2026-11-06_41fe8e1b-part1.md) | [JSONL](./data/41fe8e1b-243b-46de-b62f-e4d11454d6a5.jsonl) (1.9 MB) |
| `2026-11-12 19:49` | `Claude Code` | `_global` | `032c9959` | 3 | **3** | 0 | [열기 (단일)](./sessions/claude/2026-11-12_032c9959.md) | [JSONL](./data/032c9959-d14d-4c16-b5ab-29fd54c7ae9a.jsonl) (4.7 KB) |
| `2026-11-12 18:30` | `Antigravity CLI` | `_global` | `6f8c2357` | 2 | **2** | 0 | [열기 (단일)](./sessions/antigravity/2026-11-12_6f8c2357.md) | [JSONL](./data/6f8c2357-8ab5-4d97-974b-35cd4dc919ba.jsonl) (8.3 KB) |
| `2026-11-12 13:45` | `Antigravity CLI` | `_global` | `31d90217` | 2 | **2** | 22 | [열기 (단일)](./sessions/antigravity/2026-11-12_31d90217.md) | [JSONL](./data/31d90217-15ee-479a-96e9-2a7162bdc02e.jsonl) (42.9 KB) |
| `2026-11-12 01:11` | `Antigravity CLI` | `_global` | `67f8c3b7` | 66 | **64** | 471 | [열기 (Part 1/3)](./sessions/antigravity/2026-11-06_67f8c3b7-part1.md) | [JSONL](./data/67f8c3b7-91e2-47c9-888a-9f619592dd91.jsonl) (1.1 MB) |
| `2026-11-06 19:59` | `Claude Code` | `_global` | `f8a26667` | 219 | **445** | 1,011 | [열기 (Part 1/6)](./sessions/claude/2026-10-31_f8a26667-part1.md) | [JSONL](./data/f8a26667-53d6-4acf-88a2-c199b81c3dff.jsonl) (2.6 MB) |
| `2026-11-04 12:40` | `Antigravity CLI` | `dev-tools/ebpf-wire-to-code-tracer` | `45f25f88` | 53 | **83** | 1,616 | [열기 (Part 1/6)](./sessions/antigravity/2026-10-29_45f25f88-part1.md) | [JSONL](./data/45f25f88-9607-401d-a2e5-b0db31c3e77b.jsonl) (3.0 MB) |
| `2026-10-31 03:25` | `Claude Code` | `github-gardenning` | `e03064c2` | 2 | **2** | 4 | [열기 (단일)](./sessions/claude/2026-10-31_e03064c2.md) | [JSONL](./data/e03064c2-1269-4b59-9c36-bf9b6cd25b0e.jsonl) (8.7 KB) |
| `2026-10-31 02:16` | `Claude Code` | `coralstay-software-factory` | `ad962924` | 43 | **121** | 267 | [열기 (Part 1/2)](./sessions/claude/2026-10-30_ad962924-part1.md) | [JSONL](./data/ad962924-e130-465f-92f0-3de18f911fac.jsonl) (650.6 KB) |
| `2026-10-30 22:36` | `Antigravity CLI` | `_global` | `e20b1a6b` | 65 | **83** | 597 | [열기 (Part 1/3)](./sessions/antigravity/2026-10-29_e20b1a6b-part1.md) | [JSONL](./data/e20b1a6b-8b24-4553-b961-be5a857dd841.jsonl) (1.3 MB) |
| `2026-10-30 20:36` | `Claude Code` | `coralstay-software-factory/claude-code-agile-hooks` | `a1185026` | 45 | **99** | 174 | [열기 (단일)](./sessions/claude/2026-10-29_a1185026.md) | [JSONL](./data/a1185026-91d4-4e7e-8672-623197a8eeae.jsonl) (498.7 KB) |
| `2026-10-30 20:16` | `Claude Code` | `toy-project/react-next-spring-postgresql-terraform-aws` | `2e47bfd1` | 3 | **8** | 8 | [열기 (단일)](./sessions/claude/2026-10-30_2e47bfd1.md) | [JSONL](./data/2e47bfd1-6b8d-4485-8abc-13efc8f99dc2.jsonl) (22.8 KB) |
| `2026-10-30 20:14` | `Claude Code` | `toy-project/react-next-spring-postgresql-terraform-aws` | `8c2f73ab` | 1 | **1** | 0 | [열기 (단일)](./sessions/claude/2026-10-30_8c2f73ab.md) | [JSONL](./data/8c2f73ab-165b-4238-bdf8-ce6e842d8cca.jsonl) (1.6 KB) |
| `2026-10-30 20:13` | `Claude Code` | `toy-project/react-next-spring-postgresql-terraform-aws` | `4fcbb30e` | 32 | **121** | 201 | [열기 (Part 1/2)](./sessions/claude/2026-10-29_4fcbb30e-part1.md) | [JSONL](./data/4fcbb30e-5e8e-4b52-bab9-66faabe795ec.jsonl) (595.1 KB) |
| `2026-10-30 12:03` | `Antigravity CLI` | `freeride/doctree` | `e58e1a5e` | 33 | **71** | 564 | [열기 (Part 1/2)](./sessions/antigravity/2026-10-29_e58e1a5e-part1.md) | [JSONL](./data/e58e1a5e-e060-4586-9866-ad3aaaf09bae.jsonl) (1001.3 KB) |
| `2026-10-30 11:46` | `Antigravity CLI` | `_global` | `614ec929` | 34 | **34** | 62 | [열기 (단일)](./sessions/antigravity/2026-10-30_614ec929.md) | [JSONL](./data/614ec929-0db7-4417-a1b9-f36a71bfc229.jsonl) (272.1 KB) |
| `2026-10-30 09:42` | `Claude Code` | `toy-project/react-next-spring-postgresql-terraform-aws` | `603205ae` | 23 | **99** | 167 | [열기 (단일)](./sessions/claude/2026-10-29_603205ae.md) | [JSONL](./data/603205ae-2795-47ac-b743-866ef1ac71fb.jsonl) (487.8 KB) |
| `2026-10-29 18:58` | `Antigravity CLI` | `_global` | `c3c4087a` | 2 | **2** | 3 | [열기 (단일)](./sessions/antigravity/2026-10-29_c3c4087a.md) | [JSONL](./data/c3c4087a-46a1-4cd0-a63d-71973f48b989.jsonl) (11.4 KB) |
| `2026-10-29 18:55` | `Antigravity CLI` | `_global` | `3a82ae24` | 18 | **25** | 125 | [열기 (단일)](./sessions/antigravity/2026-10-29_3a82ae24.md) | [JSONL](./data/3a82ae24-21a1-418a-81e1-365f0e95d808.jsonl) (250.3 KB) |
| `2026-10-29 16:00` | `Antigravity CLI` | `dev-tools/ebpf-wire-to-code-tracer` | `fe34d401` | 26 | **31** | 214 | [열기 (단일)](./sessions/antigravity/2026-10-29_fe34d401.md) | [JSONL](./data/fe34d401-df1b-4bbe-882c-8b76b532a5e2.jsonl) (485.7 KB) |
| `2026-10-29 10:22` | `Antigravity CLI` | `freeride/doctree` | `755c6352` | 2 | **1** | 34 | [열기 (단일)](./sessions/antigravity/2026-10-29_755c6352.md) | [JSONL](./data/755c6352-8ebb-4f97-be78-f9f0eace76a1.jsonl) (60.9 KB) |
| `2026-10-29 10:14` | `Antigravity CLI` | `freeride/doctree` | `8391e41c` | 1 | **0** | 3 | [열기 (단일)](./sessions/antigravity/2026-10-29_8391e41c.md) | [JSONL](./data/8391e41c-6d0a-4a76-9ecd-a295a360c30f.jsonl) (2.7 KB) |
| `2026-10-29 09:26` | `Antigravity CLI` | `freeride/doctree` | `336a5109` | 2 | **2** | 31 | [열기 (단일)](./sessions/antigravity/2026-10-29_336a5109.md) | [JSONL](./data/336a5109-ea4c-48f2-8cff-1d3370c1aebc.jsonl) (57.4 KB) |
| `2026-10-29 09:19` | `Antigravity CLI` | `freeride/doctree` | `da23ca65` | 43 | **53** | 559 | [열기 (Part 1/2)](./sessions/antigravity/2026-10-28_da23ca65-part1.md) | [JSONL](./data/da23ca65-1045-44d4-9202-6e33f7576da9.jsonl) (860.5 KB) |
| `2026-10-28 16:19` | `Claude Code` | `toy-project/react-next-spring-postgresql-terraform-aws` | `2640a17a` | 1 | **1** | 0 | [열기 (단일)](./sessions/claude/2026-10-28_2640a17a.md) | [JSONL](./data/2640a17a-6905-42de-9733-51764d1a79dd.jsonl) (943 B) |
| `2026-10-28 01:51` | `Antigravity CLI` | `_global` | `9a41f864` | 1 | **0** | 0 | [열기 (단일)](./sessions/antigravity/2026-10-28_9a41f864.md) | [JSONL](./data/9a41f864-6638-40de-9486-b95c70478d46.jsonl) (372 B) |
| `2026-10-28 01:49` | `Antigravity CLI` | `freeride` | `09ed4649` | 2 | **3** | 34 | [열기 (단일)](./sessions/antigravity/2026-10-28_09ed4649.md) | [JSONL](./data/09ed4649-bed5-4038-b61e-1a53681a38dd.jsonl) (76.2 KB) |
| `2026-10-28 01:07` | `Antigravity CLI` | `_global` | `a5134866` | 5 | **5** | 45 | [열기 (단일)](./sessions/antigravity/2026-10-28_a5134866.md) | [JSONL](./data/a5134866-f2b7-4544-a4ed-00e861821bbb.jsonl) (106.1 KB) |
| `2026-10-28 01:00` | `Antigravity CLI` | `freeride` | `7b9d6682` | 4 | **9** | 122 | [열기 (단일)](./sessions/antigravity/2026-10-28_7b9d6682.md) | [JSONL](./data/7b9d6682-f3d4-4bd0-b4a2-17b0b93415e2.jsonl) (178.6 KB) |
| `2026-10-28 00:48` | `Antigravity CLI` | `freeride` | `66805d94` | 31 | **29** | 111 | [열기 (단일)](./sessions/antigravity/2026-10-27_66805d94.md) | [JSONL](./data/66805d94-b8c8-41b5-a395-5368df48c959.jsonl) (258.7 KB) |
| `2026-10-28 00:19` | `Antigravity CLI` | `freeride` | `4946d2e8` | 60 | **63** | 736 | [열기 (Part 1/2)](./sessions/antigravity/2026-10-27_4946d2e8-part1.md) | [JSONL](./data/4946d2e8-26d5-40e9-a55e-8d8b8f7001ce.jsonl) (1.1 MB) |
| `2026-10-27 15:38` | `Antigravity CLI` | `_global` | `4949b027` | 47 | **47** | 99 | [열기 (단일)](./sessions/antigravity/2026-10-27_4949b027.md) | [JSONL](./data/4949b027-56ef-428e-a831-3840bbac8d14.jsonl) (461.5 KB) |
| `2026-10-25 19:13` | `Antigravity CLI` | `_global` | `b22846a6` | 1 | **1** | 10 | [열기 (단일)](./sessions/antigravity/2026-10-25_b22846a6.md) | [JSONL](./data/b22846a6-dfaf-4941-96c4-05ce979adcfd.jsonl) (22.4 KB) |
| `2026-10-25 19:12` | `Antigravity CLI` | `_global` | `1dcc9c7c` | 2 | **0** | 8 | [열기 (단일)](./sessions/antigravity/2026-10-25_1dcc9c7c.md) | [JSONL](./data/1dcc9c7c-e9b0-4aac-9131-9f7b94244e17.jsonl) (9.8 KB) |
| `2026-10-25 13:38` | `Antigravity CLI` | `_global` | `f7abab8f` | 14 | **12** | 455 | [열기 (Part 1/2)](./sessions/antigravity/2026-10-23_f7abab8f-part1.md) | [JSONL](./data/f7abab8f-7e74-48d1-ad18-7b126668eac7.jsonl) (675.1 KB) |
| `2026-10-25 13:21` | `Antigravity CLI` | `_global` | `14c0d72b` | 14 | **13** | 255 | [열기 (단일)](./sessions/antigravity/2026-10-25_14c0d72b.md) | [JSONL](./data/14c0d72b-1ca8-47b0-bb4b-d51d8b1b683f.jsonl) (461.1 KB) |
| `2026-10-25 10:57` | `Antigravity CLI` | `_global` | `60602f0f` | 14 | **13** | 212 | [열기 (단일)](./sessions/antigravity/2026-10-24_60602f0f.md) | [JSONL](./data/60602f0f-8aa4-4b8e-84bf-71d32bcd7bd5.jsonl) (346.3 KB) |
| `2026-10-25 10:44` | `Antigravity CLI` | `_global` | `fbabf4f7` | 2 | **2** | 48 | [열기 (단일)](./sessions/antigravity/2026-10-25_fbabf4f7.md) | [JSONL](./data/fbabf4f7-d289-4f4a-adac-77a3f6092b02.jsonl) (67.4 KB) |
| `2026-10-25 09:49` | `Antigravity CLI` | `_global` | `f579beb6` | 42 | **45** | 1,261 | [열기 (Part 1/3)](./sessions/antigravity/2026-10-24_f579beb6-part1.md) | [JSONL](./data/f579beb6-1fea-4b67-a6b2-d189b0ae514c.jsonl) (1.8 MB) |
| `2026-10-24 20:33` | `Antigravity CLI` | `freeride/handcrafted-cpp` | `5cd621e5` | 45 | **46** | 1,175 | [열기 (Part 1/4)](./sessions/antigravity/2026-10-24_5cd621e5-part1.md) | [JSONL](./data/5cd621e5-ddd0-4815-a936-290b452978da.jsonl) (1.9 MB) |
| `2026-10-24 09:20` | `Antigravity CLI` | `freeride/handcrafted-cpp` | `214fadbf` | 15 | **48** | 485 | [열기 (Part 1/2)](./sessions/antigravity/2026-10-23_214fadbf-part1.md) | [JSONL](./data/214fadbf-7c35-4f61-b000-6bcae845b5a3.jsonl) (806.7 KB) |
| `2026-10-23 18:09` | `Antigravity CLI` | `_global` | `e6cc3be2` | 17 | **14** | 67 | [열기 (단일)](./sessions/antigravity/2026-10-23_e6cc3be2.md) | [JSONL](./data/e6cc3be2-dc38-4bf5-b7c3-a61e81b3db64.jsonl) (185.7 KB) |
| `2026-10-23 17:11` | `Antigravity CLI` | `_global` | `f3c8eaf7` | 11 | **10** | 30 | [열기 (단일)](./sessions/antigravity/2026-10-23_f3c8eaf7.md) | [JSONL](./data/f3c8eaf7-2919-44fc-8580-8f0821f525f7.jsonl) (73.8 KB) |
| `2026-10-23 14:56` | `Antigravity CLI` | `freeride/handcrafted-cpp` | `b63200fc` | 11 | **11** | 53 | [열기 (단일)](./sessions/antigravity/2026-10-23_b63200fc.md) | [JSONL](./data/b63200fc-7ff1-44a9-8064-dad26aa7b892.jsonl) (107.5 KB) |
| `2026-10-23 10:30` | `Antigravity CLI` | `freeride/handcrafted-cpp` | `c7b23594` | 2 | **2** | 10 | [열기 (단일)](./sessions/antigravity/2026-10-23_c7b23594.md) | [JSONL](./data/c7b23594-b583-4a9b-ad38-0789b1ab29ce.jsonl) (17.1 KB) |
| `2026-10-23 09:01` | `Antigravity CLI` | `freeride/handcrafted-cpp` | `15ea7f6a` | 3 | **3** | 16 | [열기 (단일)](./sessions/antigravity/2026-10-22_15ea7f6a.md) | [JSONL](./data/15ea7f6a-cd6e-4650-a6bb-52ce9c208534.jsonl) (35.6 KB) |
| `2026-10-22 19:16` | `Antigravity CLI` | `_global` | `a4ab3fa1` | 51 | **58** | 88 | [열기 (단일)](./sessions/antigravity/2026-10-22_a4ab3fa1.md) | [JSONL](./data/a4ab3fa1-a0ee-4456-8ed2-0cb4690deb6e.jsonl) (402.6 KB) |
| `2026-10-03 13:32` | `Claude Code` | `_global` | `7078a0e1` | 0 | **1** | 0 | [열기 (단일)](./sessions/claude/2026-10-03_7078a0e1.md) | [JSONL](./data/7078a0e1-7a19-491c-b7a9-b77b132cbc99.jsonl) (677 B) |

---

## 🛡️ 보존 · 경량화 · 공개 정화 원칙

- **응답·생성 프롬프트 전문 무손실**: 사용자 입력(`user`)과 에이전트 출력(`assistant`, 생성 프롬프트·판정·리포트 포함)은 절단 없이 전문 보존합니다.
- **도구 실행 경량화 + 무결성 지문**: 실행 명령(`run_command`/`Bash`)과 검증 결과는 앞뒤 핵심 구간 + 원본 SHA-256 지문으로 보존하고, 단순 대용량 파일 읽기(`read_file` 등)는 크기·줄 수·해시 1줄 요약으로 압축해 Git 비대화를 방지합니다.
- **Append-only + 공개 정화**: 원본 로그가 삭제돼도 직전 `trajectories/data/*.jsonl`을 승계하며, 모든 본문은 시크릿·PII·로컬 계정명 정화 필터를 거칩니다.
- **통합 검색**: `central-docs -f "<검색어>"` 실행 시 파일명·사용자 프롬프트뿐 아니라 에이전트 응답·생성 프롬프트·실행 명령까지 동시에 검색됩니다.
