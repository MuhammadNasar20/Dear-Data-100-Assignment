# Dear-Data-100-Assignment
//IN1007 Creative Coding sketches and Dear Data 100 data
// Dear Data 100 | Week 7 sketch: the diamond edge is now frozen, and a light beats around it like a heartbeat.
// Data: minutes spent writing a book, Monday to Friday, weeks 1 to 7 (placeholder numbers), 55 data items.
// Inspiration: Generative Design by Bohnacker, Gross, Laub and Lazzeroni
// (http://www.generative-gestaltung.de/2/), especially the glowing line work of P_2_2_4_01.

// MEDIA (sounds): loads the Sound library so the sketch can make noise.
import processing.sound.*;

// DATA: weeks 1 to 5 have one value per day, and weeks 6 and 7 have three values per day (morning, afternoon, evening).
String[] dayNames = {"Mon", "Tue", "Wed", "Thu", "Fri"};
String[] partNames = {"morning", "afternoon", "evening"};
float[][] minutes = {
  {15}, {52}, {138}, {64}, {58},
  {10}, {71}, {126}, {47}, {63},
  {22}, {58}, {152}, {69}, {41},
  {14}, {66}, {119}, {55}, {72},
  {18}, {49}, {144}, {61}, {67},
  {25, 120, 85}, {40, 150, 95}, {35, 165, 110}, {30, 140, 100}, {20, 130, 90},
  {8, 12, 15}, {5, 145, 95}, {30, 155, 105}, {25, 135, 120}, {12, 150, 20}
};

// VARIABLES: these store the settings and the things the sketch needs to remember.
int itemCount;
float boxSize = 46;
float minGap = 95;
float[] xs;
float[] ys;
DayBox[] boxes;
int activeIndex = -1;
float glow = 0;

// MEDIA (sounds): these are the sound makers and their envelopes (how each sound starts and fades).
WhiteNoise crack;
BrownNoise rumble;
Env crackEnv;
Env rumbleEnv;

// SKETCHES: setup() runs once at the start to prepare everything.
void setup()
{
  size(1200, 760);
  randomSeed(42);
  itemCount = minutes.length;
  xs = new float[itemCount];
  ys = new float[itemCount];
  boxes = new DayBox[itemCount];

  // LOOPS: this loop gives every box a random position that is not too close to the others.
  for (int i = 0; i < itemCount; i = i + 1)
  {
    float x = width / 2;
    float y = height / 2;
    boolean placed = false;
    int tries = 0;

    while (!placed && tries < 5000)
    {
      x = random(90, width - 90);
      y = random(110, height - 110);
      placed = isFarEnough(x, y, i);
      tries = tries + 1;
    }

    xs[i] = x;
    ys[i] = y;
  }

  // CLASSES AND OBJECTS: this loop makes one DayBox object for each day.
  for (int i = 0; i < itemCount; i = i + 1)
  {
    boxes[i] = new DayBox(xs[i], ys[i], boxSize, minutes[i], i);
  }

  // MEDIA (sounds): this creates the two sounds and their envelopes ready to be played.
  crack = new WhiteNoise(this);
  rumble = new BrownNoise(this);
  crackEnv = new Env(this);
  rumbleEnv = new Env(this);
}

// SKETCHES: draw() runs about 60 times a second and redraws the whole picture.
void draw()
{
  background(0);

  String info = "Tap a box to hear thunder";

  // DECISIONS: if the mouse is over a box it gets brighter and its details show at the bottom.
  for (int i = 0; i < boxes.length; i = i + 1)
  {
    boolean hovered = boxes[i].contains(mouseX, mouseY);
    float extra = 0;
    if (hovered)
    {
      extra = 0.3;
      info = boxes[i].label();
    }
    if (i == activeIndex)
    {
      extra = max(extra, glow);
    }
    boxes[i].display(extra);
  }

  // INTERACTION: the glow from a tap fades away a little every frame.
  glow = glow * 0.93;

  // DATA VISUALISATION: this writes the title, the info line and the key on the screen.
  fill(210, 200, 240);
  textAlign(LEFT, CENTER);
  textSize(18);
  text("Time spent writing a book: weeks 1 to 7 (" + countItems() + " data items)", 30, 30);
  textAlign(CENTER, CENTER);
  textSize(16);
  text(info, width / 2, height - 55);
  textAlign(LEFT, CENTER);
  textSize(12);
  text("Weeks 6 and 7: top band morning, middle afternoon, bottom evening. Brighter purple means more minutes.", 30, height - 25);
}

// INTERACTION: this runs once per mouse click, finds the box that was clicked and plays the thunder.
void mousePressed()
{
  for (int i = 0; i < boxes.length; i = i + 1)
  {
    if (boxes[i].contains(mouseX, mouseY))
    {
      activeIndex = i;
      glow = 1;
      playThunder(boxes[i].intensity);
    }
  }
}

// MEDIA (sounds): this method plays a short crackle and a longer rumble, louder for days with more minutes in total.
void playThunder(float intensity)
{
  crackEnv.play(crack, 0.001, 0.04, 0.5, 0.25);
  rumbleEnv.play(rumble, 0.02, 0.2, 0.3 + 0.6 * intensity, 1.2);
}

// METHODS: this method answers true if a spot is far enough away from all the boxes placed so far.
boolean isFarEnough(float x, float y, int count)
{
  for (int j = 0; j < count; j = j + 1)
  {
    if (dist(x, y, xs[j], ys[j]) < minGap)
    {
      return false;
    }
  }
  return true;
}

// METHODS: this method counts every data item, so a box with three values counts as three.
int countItems()
{
  int total = 0;
  for (int i = 0; i < minutes.length; i = i + 1)
  {
    total = total + minutes[i].length;
  }
  return total;
}

// METHODS: this method turns minutes into text, for example 138 becomes "2h 18m".
String formatTime(float m)
{
  int totalMins = int(m);
  int hours = totalMins / 60;
  int mins = totalMins % 60;
  if (hours > 0)
  {
    return hours + "h " + mins + "m";
  }
  return mins + "m";
}

// METHODS: these two methods find the x and y of a point that is t of the way around the diamond (0 top, 1 right, 2 bottom, 3 left, 4 back to the top).
float diamondX(float cx, float d, float t)
{
  float[] px = {cx, cx + d, cx, cx - d};
  int a = int(t) % 4;
  int b = (a + 1) % 4;
  return lerp(px[a], px[b], t - int(t));
}

float diamondY(float cy, float d, float t)
{
  float[] py = {cy - d, cy, cy + d, cy};
  int a = int(t) % 4;
  int b = (a + 1) % 4;
  return lerp(py[a], py[b], t - int(t));
}

// CLASSES AND OBJECTS: DayBox is the blueprint for one glowing box, and each object stores the minutes for one day.
class DayBox
{
  float x, y, side;
  float[] parts;
  float[] level;
  float total;
  float intensity;
  int index;
  float phase;
  float[] sparkLength;

  // CLASSES AND OBJECTS: the constructor runs when a box is created and works out how bright each part of the day is.
  DayBox(float x, float y, float side, float[] parts, int index)
  {
    this.x = x;
    this.y = y;
    this.side = side;
    this.parts = parts;
    this.index = index;
    this.level = new float[parts.length];
    this.total = 0;
    for (int k = 0; k < parts.length; k = k + 1)
    {
      level[k] = constrain(parts[k] / 150, 0.05, 1);
      total = total + parts[k];
    }
    this.intensity = constrain(total / 300, 0.05, 1);
    this.phase = random(TWO_PI);
    this.sparkLength = new float[14];
    for (int k = 0; k < sparkLength.length; k = k + 1)
    {
      sparkLength[k] = random(8, 30);
    }
  }

  // INTERACTION: this method answers true if the mouse is on this box.
  boolean contains(float px, float py)
  {
    return abs(px - x) < side * 0.9 && abs(py - y) < side * 0.9;
  }

  // DATA: this method gives the day, week and times of this box, for example "Tue, week 7: morning 5m, afternoon 2h 25m, evening 1h 35m".
  String label()
  {
    String result = dayNames[index % 5] + ", week " + (index / 5 + 1) + ": ";
    if (parts.length == 1)
    {
      return result + formatTime(parts[0]);
    }
    for (int k = 0; k < parts.length; k = k + 1)
    {
      result = result + partNames[k] + " " + formatTime(parts[k]);
      if (k < parts.length - 1)
      {
        result = result + ", ";
      }
    }
    return result;
  }

  // ART AND CREATIVITY: this method draws the glowing bands, the falling light, the square, the frozen diamond, the heartbeat and the sparks.
  void display(float extra)
  {
    float pulse = 0.85 + 0.15 * sin(frameCount * 0.04 + phase);
    float avg = total / (150 * parts.length);
    float boxLevel = min(1, constrain(avg, 0.05, 1) * pulse + extra);
    color tint = lerpColor(color(70, 20, 140), color(235, 150, 255), boxLevel);
    float d = side * 0.95;

    // ART AND CREATIVITY: the light moves from the top point of the diamond to the bottom point, then starts again.
    float fall = (frameCount * 0.008 + phase / TWO_PI) % 1;
    float lightY = y - d + fall * 2 * d;

    // LOOPS: each part of the day is one band of layered glow, and a band shines brighter while the light passes through it.
    blendMode(ADD);
    rectMode(CENTER);
    noStroke();
    float bandH = side / parts.length;
    int layers = 12;
    for (int k = 0; k < parts.length; k = k + 1)
    {
      float bandY = y - side / 2 + bandH * (k + 0.5);
      float near = max(0, 1 - abs(lightY - bandY) / bandH);
      float lv = min(1, level[k] * pulse + extra + 0.35 * near);
      color bandTint = lerpColor(color(70, 20, 140), color(235, 150, 255), lv);
      fill(bandTint, 6 + lv * 30);
      for (int j = 0; j < layers; j = j + 1)
      {
        float f = 1 - j * 1.0 / layers;
        rect(x, bandY, side * f, bandH * f);
      }
    }

    // LOOPS: the light is a line that stays inside the diamond shape, with a fading trail above it.
    for (int s = 0; s < 8; s = s + 1)
    {
      float ty = lightY - s * 3;
      float halfWidth = d - abs(ty - y);
      if (halfWidth > 0)
      {
        float fade = 1 - s / 8.0;
        stroke(235, 150, 255, (60 + 150 * boxLevel) * fade);
        strokeWeight(2);
        line(x - halfWidth, ty, x + halfWidth, ty);
      }
    }
    blendMode(BLEND);

    noFill();
    stroke(255, 230, 255, 90 + boxLevel * 120);
    strokeWeight(1.5);
    rect(x, y, side, side, 6);

    // ART AND CREATIVITY: the diamond edge is frozen, so it keeps one fixed colour and does not pulse.
    stroke(120, 60, 200, 150);
    quad(x, y - d, x + d, y, x, y + d, x - d, y);

    // ART AND CREATIVITY: a light travels around the frozen edge and swells on each beat like a heartbeat, with a fading trail behind it.
    blendMode(ADD);
    float t = (frameCount * 0.02 + phase / TWO_PI * 4) % 4;
    float beat = pow(max(0, sin(frameCount * 0.12 + phase)), 6);
    for (int s = 0; s < 12; s = s + 1)
    {
      float ts = t - s * 0.04;
      if (ts < 0)
      {
        ts = ts + 4;
      }
      float fade = 1 - s / 12.0;
      stroke(235, 150, 255, (90 + 165 * boxLevel) * fade);
      strokeWeight((4 + 6 * beat) * fade);
      point(diamondX(x, d, ts), diamondY(y, d, ts));
    }
    blendMode(BLEND);

    strokeWeight(1);
    stroke(tint, 60 + boxLevel * 150);
    for (int k = 0; k < sparkLength.length; k = k + 1)
    {
      float angle = TWO_PI * k / sparkLength.length;
      float x1 = x + cos(angle) * d;
      float y1 = y + sin(angle) * d;
      float x2 = x + cos(angle) * (d + sparkLength[k] * boxLevel);
      float y2 = y + sin(angle) * (d + sparkLength[k] * boxLevel);
      line(x1, y1, x2, y2);
    }
  }
}
