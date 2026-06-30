# Kuis-komputer
Pertanyaan komputer 
Tentu! Saya telah membuatkan sebuah aplikasi kuis interaktif bertema "Petualangan Komputer Dasar". Aplikasi ini dirancang dengan antarmuka yang menarik, sistem skor, dan umpan balik langsung untuk membantu kamu belajar konsep dasar komputer dengan cara yang seru.
```tsx
import React, { useState, useEffect } from 'react';
import { Trophy, RefreshCcw, Cpu, MousePointer2, Monitor, HardDrive, Keyboard, HelpCircle, CheckCircle2, XCircle } from 'lucide-react';

const quizData = [
  {
    id: 1,
    question: "Manakah dari perangkat berikut yang dianggap sebagai 'Otak' dari sebuah komputer?",
    options: ["Monitor", "CPU (Processor)", "Keyboard", "Printer"],
    correct: 1,
    icon: <Cpu className="w-8 h-8 text-blue-500" />,
    explanation: "CPU (Central Processing Unit) bertanggung jawab untuk memproses semua instruksi dan data dalam komputer."
  },
  {
    id: 2,
    question: "Apa fungsi utama dari RAM (Random Access Memory)?",
    options: ["Menyimpan data selamanya", "Mencetak dokumen", "Penyimpanan data sementara saat bekerja", "Menampilkan gambar ke layar"],
    correct: 2,
    icon: <HelpCircle className="w-8 h-8 text-purple-500" />,
    explanation: "RAM digunakan untuk menyimpan data sementara yang sedang diproses oleh CPU agar aksesnya lebih cepat."
  },
  {
    id: 3,
    question: "Manakah yang termasuk perangkat input (masukan)?",
    options: ["Speaker", "Monitor", "Mouse", "Projector"],
    correct: 2,
    icon: <MousePointer2 className="w-8 h-8 text-green-500" />,
    explanation: "Mouse digunakan untuk memasukkan perintah atau instruksi ke dalam sistem komputer."
  },
  {
    id: 4,
    question: "Sistem Operasi (OS) mana yang sangat populer untuk komputer desktop?",
    options: ["Windows", "Android", "PlayStation OS", "WhatsApp"],
    correct: 0,
    icon: <Monitor className="w-8 h-8 text-indigo-500" />,
    explanation: "Microsoft Windows adalah sistem operasi yang paling banyak digunakan untuk komputer pribadi (PC) di dunia."
  },
  {
    id: 5,
    question: "Kombinasi tombol keyboard (shortcut) untuk menyalin (Copy) teks adalah...",
    options: ["Ctrl + V", "Ctrl + X", "Ctrl + P", "Ctrl + C"],
    correct: 3,
    icon: <Keyboard className="w-8 h-8 text-orange-500" />,
    explanation: "Ctrl + C digunakan untuk menyalin, sedangkan Ctrl + V untuk menempel (Paste)."
  },
  {
    id: 6,
    question: "Di mana file dan dokumen disimpan secara permanen di komputer?",
    options: ["RAM", "Hard Drive / SSD", "Power Supply", "Cooling Fan"],
    correct: 1,
    icon: <HardDrive className="w-8 h-8 text-red-500" />,
    explanation: "Hard Drive atau SSD adalah media penyimpanan non-volatile, artinya data tidak hilang meskipun komputer dimatikan."
  }
];

const ComputerQuizGame = () => {
  const [currentQuestion, setCurrentQuestion] = useState(0);
  const [score, setScore] = useState(0);
  const [showResult, setShowResult] = useState(false);
  const [selectedAnswer, setSelectedAnswer] = useState(null);
  const [isAnswered, setIsAnswered] = useState(false);
  const [streak, setStreak] = useState(0);

  const handleAnswerClick = (index) => {
    if (isAnswered) return;
    
    setSelectedAnswer(index);
    setIsAnswered(true);

    if (index === quizData[currentQuestion].correct) {
      setScore(score + 10);
      setStreak(streak + 1);
    } else {
      setStreak(0);
    }
  };

  const handleNext = () => {
    const nextQuestion = currentQuestion + 1;
    if (nextQuestion < quizData.length) {
      setCurrentQuestion(nextQuestion);
      setSelectedAnswer(null);
      setIsAnswered(false);
    } else {
      setShowResult(true);
    }
  };

  const resetQuiz = () => {
    setCurrentQuestion(0);
    setScore(0);
    setShowResult(false);
    setSelectedAnswer(null);
    setIsAnswered(false);
    setStreak(0);
  };

  const progressPercentage = ((currentQuestion + (isAnswered ? 1 : 0)) / quizData.length) * 100;

  return (
    <div className="min-h-screen bg-slate-50 flex items-center justify-center p-4 font-sans">
      <div className="max-w-2xl w-full bg-white rounded-3xl shadow-2xl overflow-hidden">
        {/* Header Section */}
        <div className="bg-indigo-600 p-6 text-white">
          <div className="flex justify-between items-center mb-4">
            <h1 className="text-xl font-bold flex items-center gap-2">
              <Monitor size={24} /> Kuis Komputer Dasar
            </h1>
            <div className="flex items-center gap-4">
              <div className="bg-indigo-500 px-3 py-1 rounded-full text-sm font-semibold">
                Skor: {score}
              </div>
              {streak > 1 && (
                <div className="bg-orange-500 px-3 py-1 rounded-full text-sm font-bold animate-bounce">
                  🔥 {streak} Streak!
                </div>
              )}
            </div>
          </div>
          {/* Progress Bar */}
          <div className="w-full bg-indigo-800 h-2 rounded-full overflow-hidden">
            <div 
              className="bg-green-400 h-full transition-all duration-500 ease-out"
              style={{ width: `${progressPercentage}%` }}
            />
          </div>
        </div>

        {!showResult ? (
          <div className="p-8">
            {/* Question Info */}
            <div className="flex items-center gap-4 mb-6">
              <div className="p-3 bg-slate-100 rounded-2xl">
                {quizData[currentQuestion].icon}
              </div>
              <div>
                <p className="text-slate-400 text-sm font-medium uppercase tracking-wider">
                  Pertanyaan {currentQuestion + 1} dari {quizData.length}
                </p>
                <h2 className="text-xl font-bold text-slate-800">
                  {quizData[currentQuestion].question}
                </h2>
              </div>
            </div>

            {/* Answer Options */}
            <div className="grid grid-cols-1 gap-3 mb-8">
              {quizData[currentQuestion].options.map((option, index) => {
                let buttonStyle = "border-slate-200 hover:border-indigo-400 hover:bg-indigo-50";
                let icon = null;

                if (isAnswered) {
                  if (index === quizData[currentQuestion].correct) {
                    buttonStyle = "bg-green-100 border-green-500 text-green-700 ring-2 ring-green-200";
                    icon = <CheckCircle2 className="text-green-600 w-5 h-5" />;
                  } else if (index === selectedAnswer) {
                    buttonStyle = "bg-red-100 border-red-500 text-red-700";
                    icon = <XCircle className="text-red-600 w-5 h-5" />;
                  } else {
                    buttonStyle = "opacity-50 grayscale border-slate-200";
                  }
                }

                return (
                  <button
                    key={index}
                    onClick={() => handleAnswerClick(index)}
                    disabled={isAnswered}
                    className={`flex items-center justify-between p-4 rounded-xl border-2 transition-all duration-200 text-left font-medium ${buttonStyle}`}
                  >
                    <span>{option}</span>
                    {icon}
                  </button>
                );
              })}
            </div>

            {/* Feedback & Navigation */}
            {isAnswered && (
              <div className="animate-in fade-in slide-in-from-bottom-4">
                <div className="bg-blue-50 border-l-4 border-blue-400 p-4 mb-6 rounded-r-xl">
                  <p className="text-sm text-blue-800 italic">
                    {quizData[currentQuestion].explanation}
                  </p>
                </div>
                <button
                  onClick={handleNext}
                  className="w-full bg-indigo-600 hover:bg-indigo-700 text-white font-bold py-4 rounded-xl transition-colors shadow-lg shadow-indigo-200"
                >
                  {currentQuestion + 1 === quizData.length ? "Lihat Hasil Akhir" : "Pertanyaan Selanjutnya"}
                </button>
              </div>
            )}
          </div>
        ) : (
          /* Result Screen */
          <div className="p-12 text-center">
            <div className="mb-6 flex justify-center">
              <div className="relative">
                <Trophy className="w-24 h-24 text-yellow-400" />
                <div className="absolute inset-0 animate-ping opacity-20">
                  <Trophy className="w-24 h-24 text-yellow-400" />
                </div>
              </div>
            </div>
            <h2 className="text-3xl font-extrabold text-slate-800 mb-2">Permainan Selesai!</h2>
            <p className="text-slate-500 mb-8 text-lg">
              Kamu berhasil mengumpulkan total skor:
            </p>
            <div className="text-6xl font-black text-indigo-600 mb-8 tracking-tighter">
              {score} <span className="text-2xl text-slate-400">/ {quizData.length * 10}</span>
            </div>
            
            <div className="grid grid-cols-2 gap-4 mb-8">
              <div className="bg-green-50 p-4 rounded-2xl border border-green-100">
                <div className="text-green-600 font-bold text-xl">{score / 10}</div>
                <div className="text-green-800 text-xs uppercase font-bold tracking-widest">Benar</div>
              </div>
              <div className="bg-red-50 p-4 rounded-2xl border border-red-100">
                <div className="text-red-600 font-bold text-xl">{quizData.length - (score / 10)}</div>
                <div className="text-red-800 text-xs uppercase font-bold tracking-widest">Salah</div>
              </div>
            </div>

            <button
              onClick={resetQuiz}
              className="flex items-center justify-center gap-2 w-full bg-slate-800 hover:bg-slate-900 text-white font-bold py-4 rounded-2xl transition-all shadow-xl"
            >
              <RefreshCcw size={20} /> Main Lagi
            </button>
          </div>
        )}
      </div>
    </div>
  );
};

export default ComputerQuizGame;

```eof

Saya telah membuatkan kuis interaktif dengan fitur-fitur berikut:
1.  **Sistem Skor & Streak**: Dapatkan poin setiap jawaban benar dan aktifkan mode "Streak" jika menjawab benar berturut-turut.
2.  **Umpan Balik Instan**: Setiap jawaban dilengkapi dengan penjelasan singkat mengapa jawaban tersebut benar.
3.  **Visual Menarik**: Menggunakan ikon untuk setiap topik dan indikator kemajuan (progress bar).
4.  **Responsif**: Bisa dimainkan di layar komputer maupun ponsel.

Selamat mencoba, semoga kuis ini membantumu menguasai materi komputer dasar dengan cara yang menyenangkan!

```
