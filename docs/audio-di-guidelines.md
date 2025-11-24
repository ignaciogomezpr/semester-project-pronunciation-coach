# Audio Dependency Injection (DI) Guidelines

Last updated: 2025-11-24  
Owner: Audio Platform Guild

These guidelines explain how to apply dependency injection (DI) to the audio analysis system (waveform extraction, noise filtering, pronunciation scoring, inference) to keep modules composable, testable, and easy to evolve.

---

## 1. Why DI Matters for Audio Services
- **Modularity:** Each audio step (e.g., `NoiseFilter`, `PronunciationScorer`) becomes a swappable service behind an interface instead of hardwired classes.
- **Testability:** DI allows replacing heavy DSP or cloud components with mocks/fakes, making unit tests deterministic and fast.
- **Maintainability:** New engines or models can be added by binding new implementations without touching call sites.
- **Observability:** Injected services can be decorated (logging, tracing) without changing business logic.

---

## 2. Defining Audio Service Contracts

Use Dart abstract classes (or platform equivalents) to declare service boundaries. Keep them thin and single-purpose.

```dart
abstract class WaveformExtractor {
  Future<AudioWaveform> extract(Uint8List rawAudio);
}

abstract class NoiseFilter {
  Future<AudioWaveform> denoise(AudioWaveform input);
}

abstract class PronunciationScorer {
  Future<ScoreResult> score(AudioWaveform input, PronunciationConfig config);
}
```

Place contracts under `lib/core/audio/contracts/` so they are implementation-agnostic and importable across features.

---

## 3. Constructor-Based Injection Example

```dart
class AudioAnalysisPipeline {
  final WaveformExtractor extractor;
  final NoiseFilter noiseFilter;
  final PronunciationScorer scorer;

  AudioAnalysisPipeline({
    required this.extractor,
    required this.noiseFilter,
    required this.scorer,
  });

  Future<ScoreResult> analyze(Uint8List rawAudio, PronunciationConfig config) async {
    final waveform = await extractor.extract(rawAudio);
    final cleaned = await noiseFilter.denoise(waveform);
    return scorer.score(cleaned, config);
  }
}
```

Benefits:
- Call site creates `AudioAnalysisPipeline` once with preferred implementations.
- Future services (e.g., `AccentDetector`) follow the same pattern.

---

## 4. Swapping Implementations via DI Container (Optional but Recommended)

```dart
final getIt = GetIt.instance;

void registerAudioServices() {
  getIt
    ..registerLazySingleton<WaveformExtractor>(() => NativeWaveformExtractor())
    ..registerLazySingleton<NoiseFilter>(() => SpectralSubtractFilter())
    ..registerLazySingleton<PronunciationScorer>(() => AzurePronunciationScorer())
    ..registerFactory<AudioAnalysisPipeline>(() => AudioAnalysisPipeline(
          extractor: getIt(),
          noiseFilter: getIt(),
          scorer: getIt(),
        ));
}
```

Best practices:
- Keep registrations together per platform (mobile/web/backend) so swapping `NoiseFilter` for a streaming-friendly alternative is one-line change.
- Use factory constructors for stateful services; lazy singletons for stateless utilities.

---

## 5. Mocking Audio Services in Unit Tests

```dart
class FakeNoiseFilter implements NoiseFilter {
  @override
  Future<AudioWaveform> denoise(AudioWaveform input) async => input;
}

class MockPronunciationScorer extends Mock implements PronunciationScorer {}

void main() {
  test('pipeline passes cleaned waveform to scorer', () async {
    final mockScorer = MockPronunciationScorer();
    when(() => mockScorer.score(any(), any())).thenAnswer(
      (_) async => ScoreResult(score: 92, details: 'mock'),
    );

    final pipeline = AudioAnalysisPipeline(
      extractor: _IdentityExtractor(),
      noiseFilter: FakeNoiseFilter(),
      scorer: mockScorer,
    );

    final result = await pipeline.analyze(Uint8List(4), PronunciationConfig.defaultConfig);

    expect(result.score, 92);
    verify(() => mockScorer.score(any(that: isA<AudioWaveform>()), any())).called(1);
  });
}
```

Key ideas:
- Tests rely on constructor injection to provide mocks/fakes.
- You can simulate alternate pipelines (e.g., bypass noise filter) without modifying production code.

---

## 6. DI Flow Diagram

```mermaid
flowchart LR
    A[DI Container] -->|binds| B[WaveformExtractor]
    A --> C[NoiseFilter]
    A --> D[PronunciationScorer]
    B --> E(AudioAnalysisPipeline)
    C --> E
    D --> E
    E --> F[Pronunciation Coach Feature]
```

This diagram shows the container resolving interfaces, assembling `AudioAnalysisPipeline`, and delivering it to feature modules.

---

## 7. Implementation Checklist
- [ ] Create/maintain contracts under `lib/core/audio/contracts/`.
- [ ] Register platform-specific implementations in DI container.
- [ ] Ensure pipelines receive dependencies via constructors.
- [ ] Provide mock/fake implementations in `test/audio/mocks/`.
- [ ] Document bindings and update when adding services (e.g., new inference engine).

Following these patterns locks in modular, testable audio services that can evolve alongside future pronunciation models and inference strategies.

