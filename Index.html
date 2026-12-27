from __future__ import annotations

import hashlib
import json
import os
import random
import shutil
import subprocess
import sys
import time
import webbrowser
from dataclasses import dataclass
from pathlib import Path

# ANSI Colors
RESET = "\033[0m"
BOLD = "\033[1m"
CYAN = "\033[96m"
GREEN = "\033[92m"
YELLOW = "\033[93m"
RED = "\033[91m"
MAGENTA = "\033[95m"
BLUE = "\033[94m"

BANK_FILE = Path("ramayana_1000_bank.json")
ASSETS_DIR = Path("assets")
AUDIO_CACHE = Path("audio_cache")

CHARACTER_IMAGES: dict[str, str] = {
    "శ్రీరాముడు": "assets/rama.png",
    "సీతాదేవి": "assets/sita.png",
    "హనుమంతుడు": "assets/hanuman.png",
    "రావణుడు": "assets/ravana.png",
}

PRAISE_LINES: tuple[str, ...] = (
    "అద్భుతం! చాలా బాగా చెప్పారు!",
    "శభాష్! మీ జ్ఞానం అమోఘం!",
    "సూపర్! ధర్మమార్గంలో మరో అడుగు!",
    "బ్రహ్మాండం! ఇలాగే కొనసాగించండి!",
)

ENCOURAGE_LINES: tuple[str, ...] = (
    "పర్వాలేదు! ప్రతి తప్పు ఒక కొత్త పాఠం.",
    "మళ్లీ ప్రయత్నించండి, తప్పకుండా సాధిస్తారు!",
    "ధైర్యంగా ఉండండి, తదుపరి ప్రశ్న మీదే!",
)

GAME_DIAGRAMS: dict[str, str] = {
    "menu": f"""{YELLOW}
  ╔══════════════════════════════════════════════════════╗
  ║  [బాలకాండ] ─► [అయోధ్యా] ─► [అరణ్య] ─► [కిష్కింధ]   ║
  ║                     │                         │      ║
  ║                     ▼                         ▼      ║
  ║              [యుద్ధకాండ] ◄─── [సుందరకాండ] ◄───┘      ║
  ╚══════════════════════════════════════════════════════╝{RESET}""",
    "fact_vs_trap": f"""{CYAN}
   ┌──────────────┐     ┌──────────────┐     ┌───────────┐
   │  ట్రాప్ ఆప్షన్ │ ──► │  సూక్ష్మ తేడా │ ──► │  +2 PTS   │
   └──────────────┘     └──────────────┘     └───────────┘{RESET}""",
    "scramble": f"""{MAGENTA}
   ╭───────────╮       ╭────────────╮       ╭──────────╮
   │ అ క్ష రా లు │  ~~~► │  పునర్నిర్మాణం │ ──► │  పేరు / పదం │
   ╰───────────╯       ╰────────────╯       ╰──────────╯{RESET}""",
    "blitz": f"""{RED}
   ⚡ [ నిజం / అబద్ధం ] ──► ⏱ టైమర్ ──► ★ వేగవంతమైన స్కోర్ ⚡{RESET}""",
    "match": f"""{GREEN}
   1. పాత్ర/స్థలం ═══╗   ╔═══ A. వివరణ
   2. ఘట్టం      ═══╬═══╬═══ B. కాండ
   3. ఆయుధం/చిహ్నం ═══╝   ╚═══ C. ఫలితం{RESET}""",
}

DIAGRAMS_BY_KANDA: dict[str, str] = {
    "బాలకాండ": f"{CYAN}  [ సరయూ నది ] ~~~>  [ అయోధ్య / మిథిల ]{RESET}",
    "అయోధ్యాకాండ": f"{GREEN}  [ అయోధ్య ] ---> ( చిత్రకూటం / గంగాతీరం ){RESET}",
    "అరణ్యకాండ": f"{RED}  [ దండకారణ్యం ] ===( జటాయువు / శబరి )===>{RESET}",
    "కిష్కింధాకాండ": f"{MAGENTA}  [ రిష్యమూక ] ---> [ కిష్కింధ ]{RESET}",
    "సుందరకాండ": f"{YELLOW}  [ సముద్ర లంఘనం ] ---> ( అశోకవనం ){RESET}",
    "యుద్ధకాండ": f"{BLUE}  [ సేతుబంధనం ] ===> [ లంక యుద్ధం ]{RESET}",
}

BASE_CARDS: tuple[tuple[str, str, str, str], ...] = (
    ("శ్రీరాముడు", "కోసల రాజ్యానికి చెందిన ధర్మమూర్తి; దశరథుడి జ్యేష్ఠ పుత్రుడు.", "బాలకాండ", "శ్రీరాముడు"),
    ("సీతాదేవి", "జనక మహారాజు కుమార్తె; రాముడి ధర్మపత్ని.", "బాలకాండ", "సీతాదేవి"),
    ("హనుమంతుడు", "వాయుపుత్రుడు; సంజీవని పర్వతం తెచ్చిన మహాభక్తుడు.", "సుందరకాండ", "హనుమంతుడు"),
    ("రావణుడు", "లంకారాజు; దశకంఠుడు అని ప్రసిద్ధి.", "యుద్ధకాండ", "రావణుడు"),
    ("అయోధ్య", "సరయూ నది తీరాన ఉన్న కోసల రాజ్య రాజధాని; శ్రీరాముడి జన్మస్థలం.", "బాలకాండ", "శ్రీరాముడు"),
    ("ధనుర్భంగం", "మిథిలలో సీతాదేవి స్వయంవరం కోసం శివధనస్సును ఎక్కుపెట్టి విరిచిన ఘట్టం.", "బాలకాండ", "శ్రీరాముడు"),
    ("చిత్రకూటం", "వనవాస ప్రారంభంలో రాముడు, సీత, లక్ష్మణుడు నివసించిన పవిత్ర కొండ; భరతుడు కలిసిన ప్రదేశం.", "అయోధ్యాకాండ", "శ్రీరాముడు"),
    ("జటాయువు", "సీతాదేవిని కాపాడే ప్రయత్నంలో రావణుడితో పోరాడిన పక్షిరాజు.", "అరణ్యకాండ", "సీతాదేవి"),
    ("కిష్కింధ", "సుగ్రీవుడు, హనుమంతుడు ఉన్న వానర రాజ్యం; వాలి వధ జరిగిన ప్రాంతం.", "కిష్కింధాకాండ", "హనుమంతుడు"),
    ("సంజీవని", "లక్ష్మణుడి మూర్ఛ తీర్చడానికి హనుమంతుడు ద్రోణాగిరి నుండి తెచ్చిన ఔషధ పర్వతం.", "యుద్ధకాండ", "హనుమంతుడు"),
    ("సేతుబంధనం", "సముద్రం దాటి లంకకు చేరడానికి వానరులు నిర్మించిన వంతెన.", "యుద్ధకాండ", "శ్రీరాముడు"),
    ("విభీషణుడు", "రావణుడి తమ్ముడు; ధర్మపక్షాన నిలిచి లంక పట్టాభిషిక్తుడైనవాడు.", "యుద్ధకాండ", "రావణుడు"),
    ("అశోకవనం", "లంకలో సీతాదేవిని ఉంచిన తోట; హనుమంతుడు ఆమెను కలిసిన స్థలం.", "సుందరకాండ", "సీతాదేవి"),
    ("దండకారణ్యం", "వనవాసంలో రాముడు, సీత, లక్ష్మణుడు సంచరించిన విశాల అరణ్యం.", "అరణ్యకాండ", "శ్రీరాముడు"),
    ("శబరి", "మాతంగ ఆశ్రమంలో రాముడికి ఎంగిలి రేగుపండ్లు సమర్పించిన భక్తురాలు.", "అరణ్యకాండ", "శ్రీరాముడు"),
    ("అగస్త్యుడు", "రాముడికి బ్రహ్మాస్త్రం ప్రసాదించిన మహాముని.", "అరణ్యకాండ", "శ్రీరాముడు"),
    ("సంపాతి", "జటాయువు సోదరుడు; సీత ఉన్న దిశను వానరులకు చెప్పిన గద్ద.", "కిష్కింధాకాండ", "హనుమంతుడు"),
    ("అంగదుడు", "వాలి కుమారుడు; లంకలో రావణుడి సభకు రాయబారిగా వెళ్లినవాడు.", "యుద్ధకాండ", "హనుమంతుడు"),
    ("మేఘనాథుడు", "ఇంద్రజిత్తు అని పిలువబడే రావణుడి కుమారుడు.", "యుద్ధకాండ", "రావణుడు"),
    ("కైకేయి", "దశరథుడి భార్య; భరతుడి పట్టాభిషేకం, రాముడి వనవాసం కోరినది.", "అయోధ్యాకాండ", "శ్రీరాముడు"),
    ("ఉర్మిళ", "జనకుడి కుమార్తె, లక్ష్మణుడి భార్య.", "బాలకాండ", "సీతాదేవి"),
    ("మండోదరి", "రావణుడి భార్య; ధర్మమార్గంలో నడవమని హితవు చెప్పినది.", "యుద్ధకాండ", "రావణుడు"),
    ("గుహుడు", "గంగానది దాటించడంలో రాముడికి సహాయపడిన నిషాద రాజు.", "అయోధ్యాకాండ", "శ్రీరాముడు"),
    ("కుంభకర్ణుడు", "రావణుడి సోదరుడు; దీర్ఘనిద్ర తర్వాత యుద్ధానికి వచ్చినవాడు.", "యుద్ధకాండ", "రావణుడు"),
)

BASE_TF: tuple[tuple[str, bool, str], ...] = (
    ("రామాయణాన్ని రచించినది వాల్మీకి మహర్షి.", True, "ఆదికవి వాల్మీకి."),
    ("మారీచుడు బంగారు లేడి రూపంలో వచ్చింది సీతాదేవిని కాపాడటానికి.", False, "రావణుడి కుట్రలో భాగంగా వచ్చాడు."),
    ("హనుమంతుడు సీతాదేవిని అశోకవనంలో కనుగొన్నాడు.", True, "సుందరకాండలోని ముఖ్య ఘట్టం."),
    ("కుంభకర్ణుడు రాముడి పక్షాన యుద్ధం చేశాడు.", False, "అతడు రావణుడి సోదరుడు."),
    ("రావణాసురుడిని సంహరించిన తర్వాత రాముడు అయోధ్యకు తిరిగి వచ్చాడు.", True, "పట్టాభిషేకం జరిగింది."),
    ("సేతుబంధనం లంకకు చేరడానికి నిర్మించిన వంతెన.", True, "యుద్ధకాండలోని ఘట్టం."),
    ("విభీషణుడు రావణుడికి గురువు.", False, "అతడు రావణుడి తమ్ముడు."),
    ("జటాయువు సీతను కాపాడేందుకు పోరాడాడు.", True, "అరణ్యకాండలోని ఘట్టం."),
)

TEMPLATES_MCQ: tuple[str, ...] = (
    "{term} ఏ కాండకు సంబంధించినది?",
    "రామాయణంలో '{term}' దేనిని సూచిస్తుంది?",
    "ట్రాప్ జాగ్రత్త: '{term}' గురించి సరైన వాక్యం ఏది?",
    "పరీక్షా ప్రశ్న — {kanda}లో '{term}' ప్రాముఖ్యత ఏమిటి?",
)


class TeluguVoice:
    def __init__(self, enabled: bool = True) -> None:
        self.enabled = enabled
        self._pygame_ready = False
        self._gtts = None

        if not self.enabled:
            return

        AUDIO_CACHE.mkdir(exist_ok=True)
        try:
            from gtts import gTTS  # type: ignore
            self._gtts = gTTS
        except Exception:
            self._gtts = None

        try:
            import pygame  # type: ignore
            pygame.mixer.init()
            self._pygame = pygame
            self._pygame_ready = True
        except Exception:
            self._pygame_ready = False

    def speak(self, text: str) -> None:
        if not self.enabled or not text.strip():
            return

        digest = hashlib.sha256(text.encode("utf-8")).hexdigest()[:16]
        mp3_path = AUDIO_CACHE / f"{digest}.mp3"

        if not mp3_path.exists():
            if self._gtts is None:
                return
            try:
                tts = self._gtts(text=text, lang="te")
                tts.save(str(mp3_path))
            except Exception:
                return

        if not mp3_path.exists():
            return

        try:
            if self._pygame_ready:
                self._pygame.mixer.music.load(str(mp3_path))
                self._pygame.mixer.music.play()
                while self._pygame.mixer.music.get_busy():
                    time.sleep(0.05)
                return

            if sys.platform == "darwin" and shutil.which("afplay"):
                subprocess.run(["afplay", str(mp3_path)], check=False)
            elif os.name == "nt":
                os.startfile(str(mp3_path))  # type: ignore[attr-defined]
            elif shutil.which("mpg123"):
                subprocess.run(["mpg123", "-q", str(mp3_path)], check=False)
        except Exception:
            pass


@dataclass(frozen=True)
class RamayanaCard:
    term: str
    definition: str
    kanda: str
    character: str = "శ్రీరాముడు"

    @property
    def diagram(self) -> str:
        return DIAGRAMS_BY_KANDA.get(self.kanda, f"{CYAN}[ రామాయణ ఘట్టం ]{RESET}")


def show_character_gallery(open_browser: bool = False) -> None:
    print(f"\n{BOLD}{YELLOW}=== పాత్రల చిత్రాలు (CHARACTER GALLERY) ==={RESET}")
    for name, rel_path in CHARACTER_IMAGES.items():
        path = Path(rel_path)
        status = f"{GREEN}ఉంది{RESET}" if path.exists() else f"{RED}ఫైల్ పెట్టాలి{RESET}"
        print(f"  • {BOLD}{name}{RESET} -> {rel_path} [{status}]")
        if open_browser and path.exists():
            webbrowser.open(path.resolve().as_uri())


def build_and_load_bank(target_count: int = 1200, rebuild: bool = False) -> dict:
    if BANK_FILE.exists() and not rebuild:
        return json.loads(BANK_FILE.read_text(encoding="utf-8"))

    rng = random.Random(2026)
    mcq_items: list[dict] = []
    tf_items: list[dict] = []

    all_defs = [c[1] for c in BASE_CARDS]
    all_kandas = sorted({c[2] for c in BASE_CARDS})
    labels = ["A", "B", "C"]

    idx = 1
    while len(mcq_items) + len(tf_items) < target_count:
        term, definition, kanda, character = rng.choice(BASE_CARDS)
        mode = idx % 5

        if mode == 4:
            stmt, is_true, note = rng.choice(BASE_TF)
            variant = rng.randint(1, 9999)
            tf_items.append(
                {
                    "id": f"TF-{idx:04d}",
                    "statement": f"{stmt} (సెట్ #{variant})",
                    "answer": is_true,
                    "note": note,
                }
            )
        elif mode in (0, 1):
            distractors = [d for d in all_defs if d != definition]
            opts = rng.sample(distractors, k=2) + [definition]
            rng.shuffle(opts)
            prompt = rng.choice(TEMPLATES_MCQ).format(term=term, kanda=kanda)
            mcq_items.append(
                {
                    "id": f"MCQ-{idx:04d}",
                    "topic": kanda,
                    "term": term,
                    "character": character,
                    "prompt": prompt,
                    "choices": dict(zip(labels, opts)),
                    "answer": labels[opts.index(definition)],
                    "explanation": definition,
                }
            )
        else:
            distractors = [k for k in all_kandas if k != kanda]
            opts = rng.sample(distractors, k=2) + [kanda]
            rng.shuffle(opts)
            mcq_items.append(
                {
                    "id": f"KND-{idx:04d}",
                    "topic": "కాండ గుర్తింపు",
                    "term": term,
                    "character": character,
                    "prompt": f"'{term}' ఏ కాండలో వస్తుంది?",
                    "choices": dict(zip(labels, opts)),
                    "answer": labels[opts.index(kanda)],
                    "explanation": f"{term} — {kanda} ({definition})",
                }
            )
        idx += 1

    payload = {
        "characters": CHARACTER_IMAGES,
        "cards": [
            {"term": t, "definition": d, "kanda": k, "character": ch}
            for t, d, k, ch in BASE_CARDS
        ],
        "mcq_bank": mcq_items,
        "tf_bank": tf_items,
    }
    BANK_FILE.write_text(json.dumps(payload, ensure_ascii=False, indent=2), encoding="utf-8")
    return payload


def game_fact_vs_trap(bank: dict, voice: TeluguVoice, rounds: int = 5) -> int:
    print(f"\n{BOLD}{CYAN}=== 1. ఫ్యాక్ట్ వర్సెస్ ట్రాప్ ==={RESET}")
    print(GAME_DIAGRAMS["fact_vs_trap"])
    selected = random.sample(bank["mcq_bank"], k=min(rounds, len(bank["mcq_bank"])))
    score = 0

    for i, q in enumerate(selected, 1):
        kanda = q["topic"]
        char_name = q.get("character", "శ్రీరాముడు")
        img_path = CHARACTER_IMAGES.get(char_name, "assets/rama.png")
        diagram = DIAGRAMS_BY_KANDA.get(kanda, f"{CYAN}[ రామాయణ ఘట్టం ]{RESET}")

        print(f"\n{BOLD}{BLUE}రౌండ్ {i}/{len(selected)} [{q['id']}] — {kanda}{RESET}")
        print(f"  {diagram}")
        print(f"  {YELLOW}పాత్ర చిత్రం:{RESET} {char_name} ({img_path})")
        print(f"{YELLOW}{q['prompt']}{RESET}")
        for k, v in q["choices"].items():
            print(f"  {YELLOW}{k}){RESET} {v}")

        voice.speak(q["prompt"])

        pick = ""
        while pick not in q["choices"]:
            pick = input("మీ సమాధానం (A/B/C): ").strip().upper()

        if pick == q["answer"]:
            praise = random.choice(PRAISE_LINES)
            print(f"{GREEN}✓ {praise} (+2 పాయింట్లు){RESET}")
            voice.speak(praise)
            score += 2
        else:
            enc = random.choice(ENCOURAGE_LINES)
            print(f"{RED}✗ సరైనది {q['answer']}. {q['explanation']} — {enc}{RESET}")
            voice.speak(f"సరైన సమాధానం {q['answer']}. {enc}")
    return score


def game_word_scramble(cards: list[RamayanaCard], voice: TeluguVoice, rounds: int = 3) -> int:
    print(f"\n{BOLD}{MAGENTA}=== 2. అక్షరాల ఆట (WORD SCRAMBLE) ==={RESET}")
    print(GAME_DIAGRAMS["scramble"])
    selected = random.sample(cards, k=min(rounds, len(cards)))
    score = 0

    for i, card in enumerate(selected, 1):
        chars = list(card.term)
        random.shuffle(chars)
        scrambled = " ".join(chars)
        img_path = CHARACTER_IMAGES.get(card.character, "assets/rama.png")
        print(f"\n{BOLD}రౌండ్ {i}/{len(selected)}{RESET} — {card.diagram}")
        print(f"  {YELLOW}పాత్ర:{RESET} {card.character} ({img_path})")
        print(f"  సూచన: {card.definition}")
        print(f"  కలిపిన అక్షరాలు: {YELLOW}{scrambled}{RESET}")
        voice.speak(f"సూచన: {card.definition}")

        guess = input("సరైన పేరు రాయండి: ").strip()
        if guess == card.term:
            praise = random.choice(PRAISE_LINES)
            print(f"{GREEN}✓ {praise} (+2 పాయింట్లు){RESET}")
            voice.speak(praise)
            score += 2
        else:
            enc = random.choice(ENCOURAGE_LINES)
            print(f"{RED}✗ సరైన పదం: {card.term} — {enc}{RESET}")
            voice.speak(f"సరైన పదం {card.term}. {enc}")
    return score


def game_speed_blitz(bank: dict, voice: TeluguVoice, rounds: int = 5) -> int:
    print(f"\n{BOLD}{RED}=== 3. స్పీడ్ బ్లిట్జ్ (నిజం / అబద్ధం) ==={RESET}")
    print(GAME_DIAGRAMS["blitz"])
    questions = random.sample(bank["tf_bank"], k=min(rounds, len(bank["tf_bank"])))
    score = 0
    start = time.time()

    for i, q in enumerate(questions, 1):
        print(f"\n{BOLD}[{i}/{len(questions)}]{RESET} {q['statement']}")
        voice.speak(q["statement"])
        ans = input("నిజం (T) లేదా అబద్ధం (F)? ").strip().upper()
        is_true = bool(q["answer"])
        if ans in ("T", "F") and (ans == "T") == is_true:
            praise = random.choice(PRAISE_LINES)
            print(f"{GREEN}✓ {praise} (+1 పాయింట్){RESET} {q['note']}")
            voice.speak(praise)
            score += 1
        else:
            enc = random.choice(ENCOURAGE_LINES)
            print(f"{RED}✗ {'నిజం' if is_true else 'అబద్ధం'}. {q['note']} — {enc}{RESET}")
            voice.speak(enc)

    elapsed = time.time() - start
    print(f"{CYAN}సమయం: {elapsed:.1f} సెకన్లు{RESET}")
    return score


def game_match_pairs(cards: list[RamayanaCard], voice: TeluguVoice, rounds: int = 4) -> int:
    print(f"\n{BOLD}{GREEN}=== 4. జతపరచండి (MATCH PAIRS) ==={RESET}")
    print(GAME_DIAGRAMS["match"])
    selected = random.sample(cards, k=min(rounds, len(cards)))
    defs = list(enumerate(selected))
    random.shuffle(defs)

    print(f"\n{BOLD}పేర్లు:{RESET}")
    for i, card in enumerate(selected, 1):
        print(f"  {YELLOW}{i}.{RESET} {card.term}  {BLUE}[{card.character}]{RESET}")

    print(f"\n{BOLD}వివరణలు:{RESET}")
    letters = ["A", "B", "C", "D"][: len(defs)]
    key_map: dict[str, int] = {}
    for letter, (orig_idx, card) in zip(letters, defs):
        print(f"  {CYAN}{letter}){RESET} {card.definition}")
        key_map[letter] = orig_idx + 1

    voice.speak("పేర్లకు తగిన వివరణలను జతపరచండి.")
    score = 0
    for i, card in enumerate(selected, 1):
        pick = input(f"{YELLOW}{i}. {card.term}{RESET} -> ({'/'.join(letters)}): ").strip().upper()
        if pick in key_map and key_map[pick] == i:
            praise = random.choice(PRAISE_LINES)
            print(f"{GREEN}  ✓ {praise} (+1 పాయింట్){RESET}")
            voice.speak(praise)
            score += 1
        else:
            correct_letter = next(k for k, v in key_map.items() if v == i)
            print(f"{RED}  ✗ సరైనది {correct_letter}.{RESET}")
    return score


def main() -> None:
    ASSETS_DIR.mkdir(exist_ok=True)
    bank = build_and_load_bank(target_count=1200, rebuild=False)
    cards = [RamayanaCard(**c) for c in bank["cards"]]
    bank_total = len(bank["mcq_bank"]) + len(bank["tf_bank"])
    voice = TeluguVoice(enabled=True)
    total_score = 0

    voice.speak("రామాయణ స్టడీ ఆర్కేడ్‌కు స్వాగతం!")

    while True:
        audio_state = f"{GREEN}ON{RESET}" if voice.enabled else f"{RED}OFF{RESET}"
        print(f"\n{BOLD}{CYAN}╔══════════════════════════════════════════════════╗{RESET}")
        print(f"{BOLD}{CYAN}║   రామాయణ స్టడీ ఆర్కేడ్ (4-IN-1 • {bank_total} Qs)      ║{RESET}")
        print(f"{BOLD}{CYAN}╚══════════════════════════════════════════════════╝{RESET}")
        print(GAME_DIAGRAMS["menu"])
        print(f"  మొత్తం స్కోర్: {BOLD}{GREEN}{total_score}{RESET}  |  తెలుగు ఆడియో: {audio_state}")
        print(f"  {YELLOW}1){RESET} ఫ్యాక్ట్ వర్సెస్ ట్రాప్ (డయాగ్రామ్ + MCQ)")
        print(f"  {YELLOW}2){RESET} అక్షరాల ఆట           (సూచన -> పేరు)")
        print(f"  {YELLOW}3){RESET} స్పీడ్ బ్లిట్జ్         (నిజం / అబద్ధం)")
        print(f"  {YELLOW}4){RESET} జతపరచండి           (4 జతల మ్యాచింగ్)")
        print(f"  {MAGENTA}G){RESET} పాత్రల చిత్రాల జాబితా (Gallery)")
        print(f"  {CYAN}A){RESET} తెలుగు ఆడియో ఆన్/ఆఫ్")
        print(f"  {BLUE}R){RESET} ప్రశ్నల బ్యాంక్ రీ-బిల్డ్")
        print(f"  {RED}Q){RESET} నిష్క్రమించు")

        choice = input("\nగేమ్ ఎంచుకోండి (1-4, G, A, R లేదా Q): ").strip().upper()
        if choice == "1":
            total_score += game_fact_vs_trap(bank, voice, rounds=5)
        elif choice == "2":
            total_score += game_word_scramble(cards, voice, rounds=3)
        elif choice == "3":
            total_score += game_speed_blitz(bank, voice, rounds=5)
        elif choice == "4":
            total_score += game_match_pairs(cards, voice, rounds=4)
        elif choice == "G":
            open_it = input("ఉన్న చిత్రాలను బ్రౌజర్‌లో తెరవాలా? (y/n): ").strip().lower() == "y"
            show_character_gallery(open_browser=open_it)
        elif choice == "A":
            voice.enabled = not voice.enabled
            print(f"{CYAN}తెలుగు ఆడియో: {'ON' if voice.enabled else 'OFF'}{RESET}")
        elif choice == "R":
            bank = build_and_load_bank(target_count=1200, rebuild=True)
            cards = [RamayanaCard(**c) for c in bank["cards"]]
            print(f"{GREEN}✓ 1,200 ప్రశ్నల బ్యాంక్ తిరిగి సిద్ధమైంది.{RESET}")
        elif choice == "Q":
            farewell = f"తుది స్కోర్ {total_score}. బాగా ఆడారు!"
            print(f"\n{BOLD}{CYAN}{farewell}{RESET}")
            voice.speak(farewell)
            break
        else:
            print(f"{RED}దయచేసి 1-4, G, A, R లేదా Q ఎంచుకోండి.{RESET}")


if __name__ == "__main__":
    main()
