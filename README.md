# Dear-Data-100-Assignment
// IN1007 Creative Coding sketches and Dear Data 100 data
// Dear Data 100 | Week 9 sketch: a still frame of blue-violet bramble lightning now glows around the edges of the screen, while the middle stays black.
// Data: minutes spent writing a book, Monday to Friday, weeks 1 to 9 (placeholder numbers), 85 data items.
// Inspiration: Generative Design by Bohnacker, Gross, Laub and Lazzeroni
// (http://www.generative-gestaltung.de/2/), especially the glowing line work of P_2_2_4_01.
// 3D inspiration: Creative Coding lesson 14 (3D Graphics), section 7 "Pushing and Popping": the two spinning ellipsoids example,
// where each object gets its own pushMatrix(), translate(), rotateY() and popMatrix().
// 3D gem look inspired by: https://www.pond5.com/stock-footage/item/156716173-sparkling-purple-round-cut-diamond-rotating-black-background
// Edge lightning inspired by purple neon lightning frame images (dreamstime.com); the flicker uses noise() from the Week 8 lecture.

// MEDIA (sounds): loads the Sound library so the sketch can make noise.
import processing.sound.*;

// DATA: weeks 1 to 5 have one value per day, and weeks 6 to 9 have three values per day (morning, afternoon, evening).
String[] dayNames = {"Mon", "Tue", "Wed", "Thu", "Fri"};
String[] partNames = {"morning", "afternoon", "evening"};
float[][] minutes = {
  {15}, {52}, {138}, {64}, {58},
  {10}, {71}, {126}, {47}, {63},
  {22}, {58}, {152}, {69}, {41},
  {14}, {66}, {119}, {55}, {72},
  {18}, {49}, {144}, {61}, {67},
  {25, 120, 85}, {40, 150, 95}, {35, 165, 110}, {30, 140, 100}, {20, 130, 90},
  {8, 12, 15}, {5, 145, 95}, {30, 155, 105}, {25, 135, 120}, {12, 150, 20},
  {10, 25, 40}, {20, 120, 60}, {35, 160, 90}, {15, 45, 30}, {25, 130, 70},
  {5, 15, 35}, {30, 90, 45}, {40, 170, 115}, {20, 140, 80}, {10, 110, 25}
};

// VARIABLES: these store the settings and the things the sketch needs to remember.
int itemCount;
float gemSize = 26;
float minGap = 85;
float[] xs;
float[] ys;
DayGem[] gems;
int activeIndex = -1;
float glow = 0;
float shake = 0;
LightningBolt[] bolts;

// MEDIA (sounds): these are the sound makers and their envelopes (how each sound starts and fades).
WhiteNoise crack;
BrownNoise rumble;
Env crackEnv;
Env rumbleEnv;

// SKETCHES: setup() runs once at the start and P3D turns on 3D drawing.
void setup()
{
  size(1280, 800, P3D);
  randomSeed(42);
  itemCount = minutes.length;
  xs = new float[itemCount];
  ys = new float[itemCount];
  gems = new DayGem[itemCount];

  // LOOPS: this loop gives every gem a random position that is not too close to the others.
  for (int i = 0; i < itemCount; i = i + 1)
  {
    float x = width / 2;
    float y = height / 2;
    boolean placed = false;
    int tries = 0;

    while (!placed && tries < 5000)
    {
      x = random(100, width - 100);
      y = random(110, height - 140);
      placed = isFarEnough(x, y, i);
      tries = tries + 1;
    }

    xs[i] = x;
    ys[i] = y;
  }

  // CLASSES AND OBJECTS: this loop makes one DayGem object for each day.
  for (int i = 0; i < itemCount; i = i + 1)
  {
    gems[i] = new DayGem(xs[i], ys[i], gemSize, minutes[i], i);
  }

  // CLASSES AND OBJECTS: this makes 4 lightning bolts, one along each edge of the screen (0 top, 1 right, 2 bottom, 3 left).
  bolts = new LightningBolt[4];
  for (int i = 0; i < bolts.length; i = i + 1)
  {
    bolts[i] = new LightningBolt(i);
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
  hint(DISABLE_DEPTH_TEST);

  String info = "Tap a gem to hear thunder and shake the screen";

  // 3D GRAPHICS: while shake is above zero the whole scene moves by a small random amount, which makes the screen shake.
  pushMatrix();
  translate(random(-shake, shake), random(-shake, shake), 0);

  // ART AND CREATIVITY: the lightning is drawn first so the gems sit on top of it.
  for (int i = 0; i < bolts.length; i = i + 1)
  {
    bolts[i].update();
    bolts[i].display();
  }

  // DECISIONS: if the mouse is over a gem it gets brighter and its details show at the bottom.
  for (int i = 0; i < gems.length; i = i + 1)
  {
    boolean hovered = gems[i].contains(mouseX, mouseY);
    float extra = 0;
    if (hovered)
    {
      extra = 0.3;
      info = gems[i].label();
    }
    if (i == activeIndex)
    {
      extra = max(extra, glow);
    }
    gems[i].display(extra);
  }
  popMatrix();

  // INTERACTION: the glow and the shake from a tap fade away a little every frame.
  glow = glow * 0.93;
  shake = shake * 0.9;

  // DATA VISUALISATION: this writes the title, the info line and the key on the screen.
  blendMode(BLEND);
  fill(210, 200, 240);
  textAlign(LEFT, CENTER);
  textSize(18);
  text("Time spent writing a book: weeks 1 to 9 (" + countItems() + " data items)", 30, 30);
  textAlign(CENTER, CENTER);
  textSize(16);
  text(info, width / 2, height - 55);
  textAlign(LEFT, CENTER);
  textSize(12);
  text("Each gem is one day. Cubes inside: morning at the top, afternoon in the middle, evening at the bottom. Brighter and faster spinning means more minutes.", 30, height - 25);
}

// INTERACTION: this runs once per mouse click, finds the gem that was clicked, plays the thunder and shakes the screen.
void mousePressed()
{
  for (int i = 0; i < gems.length; i = i + 1)
  {
    if (gems[i].contains(mouseX, mouseY))
    {
      activeIndex = i;
      glow = 1;
      shake = 6 + 10 * gems[i].intensity;
      playThunder(gems[i].intensity);
      for (int j = 0; j < bolts.length; j = j + 1)
      {
        bolts[j].flash = gems[i].intensity;
      }
    }
  }
}

// MEDIA (sounds): this method plays a short crackle and a longer rumble, louder for days with more minutes in total.
void playThunder(float intensity)
{
  crackEnv.play(crack, 0.001, 0.04, 0.5, 0.25);
  rumbleEnv.play(rumble, 0.02, 0.2, 0.3 + 0.6 * intensity, 1.2);
}

// METHODS: this method answers true if a spot is far enough away from all the gems placed so far.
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

// METHODS: this method counts every data item, so a gem with three values counts as three.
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

// 3D GRAPHICS: this method builds a cut gem from 8 sides: a flat top, a sloped crown down to the widest ring, and a pointed bottom.
void drawGem(float r, float topR, float crownH, float pointH)
{
  int sides = 8;

  beginShape();
  for (int i = 0; i < sides; i = i + 1)
  {
    float a = TWO_PI * i / sides;
    vertex(topR * cos(a), -crownH, topR * sin(a));
  }
  endShape(CLOSE);

  beginShape(QUADS);
  for (int i = 0; i < sides; i = i + 1)
  {
    float a1 = TWO_PI * i / sides;
    float a2 = TWO_PI * (i + 1) / sides;
    vertex(topR * cos(a1), -crownH, topR * sin(a1));
    vertex(topR * cos(a2), -crownH, topR * sin(a2));
    vertex(r * cos(a2), 0, r * sin(a2));
    vertex(r * cos(a1), 0, r * sin(a1));
  }
  endShape();

  beginShape(TRIANGLES);
  for (int i = 0; i < sides; i = i + 1)
  {
    float a1 = TWO_PI * i / sides;
    float a2 = TWO_PI * (i + 1) / sides;
    vertex(r * cos(a1), 0, r * sin(a1));
    vertex(r * cos(a2), 0, r * sin(a2));
    vertex(0, pointH, 0);
  }
  endShape();
}

// CLASSES AND OBJECTS: DayGem is the blueprint for one glowing gem, and each object stores the minutes for one day.
class DayGem
{
  float x, y, r;
  float topR, crownH, pointH;
  float[] parts;
  float[] level;
  float total;
  float intensity;
  int index;
  float phase;
  float[] sparkLength;

  // CLASSES AND OBJECTS: the constructor runs when a gem is created, sets its shape and works out how bright each part of the day is.
  DayGem(float x, float y, float r, float[] parts, int index)
  {
    this.x = x;
    this.y = y;
    this.r = r;
    this.topR = r * 0.6;
    this.crownH = r * 0.35;
    this.pointH = r * 1.15;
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
      sparkLength[k] = random(6, 20);
    }
  }

  // INTERACTION: this method answers true if the mouse is on this gem.
  boolean contains(float px, float py)
  {
    return abs(px - x) < r && py > y - crownH - 6 && py < y + pointH;
  }

  // DATA: this method gives the day, week and times of this gem, for example "Wed, week 8: morning 35m, afternoon 2h 40m, evening 1h 30m".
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

  // METHODS: this method gives how wide the gem is at a height inside it, so the cubes and the falling light always fit inside.
  float widthAt(float h)
  {
    if (h < 0)
    {
      return lerp(r, topR, -h / crownH);
    }
    return r * (1 - h / pointH);
  }

  // 3D GRAPHICS: this method spins the gem left and right, then draws its faces, the glowing cubes, the falling light, the frozen edge, the heartbeat and the sparks.
  void display(float extra)
  {
    float pulse = 0.85 + 0.15 * sin(frameCount * 0.04 + phase);
    float avg = constrain(total / (150 * parts.length), 0.05, 1);
    float gemLevel = min(1, avg * pulse + extra);
    color tint = lerpColor(color(70, 20, 140), color(235, 150, 255), gemLevel);
    float spin = frameCount * (0.006 + 0.02 * avg) + phase;

    // 3D GRAPHICS: like lesson 14 section 7, each gem saves the matrix, moves to its own spot, turns only around the y axis, then restores the matrix.
    pushMatrix();
    translate(x, y, 0);
    rotateX(-0.2);
    rotateY(spin);

    // ART AND CREATIVITY: the gem faces are a see-through dark purple.
    blendMode(BLEND);
    fill(60, 15, 110, 40 + gemLevel * 40);
    noStroke();
    drawGem(r, topR, crownH, pointH);

    // LOOPS: each part of the day is one glowing cube inside the gem, morning at the top and evening at the bottom.
    blendMode(ADD);
    float innerTop = -crownH * 0.7;
    float innerBottom = pointH * 0.6;
    float segH = (innerBottom - innerTop) / parts.length;
    for (int k = 0; k < parts.length; k = k + 1)
    {
      float lv = min(1, level[k] * pulse + extra);
      color cubeTint = lerpColor(color(70, 20, 140), color(235, 150, 255), lv);
      float cy = innerTop + segH * (k + 0.5);
      float w = min(segH * 0.85, widthAt(cy + segH / 2) * 1.1);
      pushMatrix();
      translate(0, cy, 0);
      noStroke();
      fill(cubeTint, 20 + lv * 40);
      box(w * 1.5);
      fill(cubeTint, 60 + lv * 120);
      stroke(cubeTint, 120 + lv * 135);
      strokeWeight(1);
      box(w);
      popMatrix();
    }

    // ART AND CREATIVITY: a ring of light falls from the flat top to the point, shrinking to fit the shape of the gem.
    float fall = (frameCount * 0.008 + phase / TWO_PI) % 1;
    float lightY = -crownH + fall * (crownH + pointH);
    float ringR = widthAt(lightY);
    noFill();
    stroke(235, 150, 255, 60 + 150 * gemLevel);
    strokeWeight(1.5);
    beginShape();
    for (int i = 0; i < 16; i = i + 1)
    {
      float a = TWO_PI * i / 16;
      vertex(ringR * cos(a), lightY, ringR * sin(a));
    }
    endShape(CLOSE);

    // ART AND CREATIVITY: the gem edge is frozen, so it keeps one fixed dark purple and does not pulse.
    blendMode(BLEND);
    noFill();
    stroke(110, 40, 190, 200);
    strokeWeight(1.2);
    drawGem(r, topR, crownH, pointH);

    // ART AND CREATIVITY: a light travels around the widest ring of the gem and swells on each beat like a heartbeat, with a fading trail.
    blendMode(ADD);
    float beat = pow(max(0, sin(frameCount * 0.12 + phase)), 6);
    for (int s = 0; s < 12; s = s + 1)
    {
      float a = frameCount * 0.05 + phase - s * 0.08;
      float fade = 1 - s / 12.0;
      stroke(235, 150, 255, (90 + 165 * gemLevel) * fade);
      strokeWeight((4 + 6 * beat) * fade);
      point(r * cos(a), 0, r * sin(a));
    }
    popMatrix();

    // ART AND CREATIVITY: the sparks stay flat around the gem and grow longer for longer days.
    blendMode(BLEND);
    strokeWeight(1);
    stroke(tint, 50 + gemLevel * 140);
    float d = r * 1.3;
    float cy = y + (pointH - crownH) / 2;
    for (int k = 0; k < sparkLength.length; k = k + 1)
    {
      float angle = TWO_PI * k / sparkLength.length;
      float x1 = x + cos(angle) * d;
      float y1 = cy + sin(angle) * d;
      float x2 = x + cos(angle) * (d + sparkLength[k] * gemLevel);
      float y2 = cy + sin(angle) * (d + sparkLength[k] * gemLevel);
      line(x1, y1, x2, y2);
    }
  }
}

// CLASSES AND OBJECTS: LightningBolt is the blueprint for one still bolt of bramble lightning that runs the whole length of one edge and never reaches the middle.
class LightningBolt
{
  int edge;
  ArrayList<float[]> segments;
  float seed;
  float brightness;
  float flash;

  // CLASSES AND OBJECTS: the constructor remembers which edge the bolt lives on and builds its shape once, so it stays still.
  LightningBolt(int edge)
  {
    this.edge = edge;
    this.seed = random(1000);
    this.flash = 0;
    this.segments = new ArrayList<float[]>();
    build();
  }

  // LOOPS: this method builds the main zig-zag from one corner to the other; u is the distance along the edge and v is how far in from the edge.
  void build()
  {
    float edgeLength = width;
    if (edge == 1 || edge == 3)
    {
      edgeLength = height;
    }
    float u = 0;
    float v = random(10, 30);
    while (u < edgeLength)
    {
      float nu = min(u + random(12, 22), edgeLength);
      float nv = constrain(v + random(-10, 10), 6, 36);
      segments.add(new float[] {u, v, nu, nv, 0});
      if (random(1) < 0.35)
      {
        addBranch(nu, nv, 1, edgeLength);
      }
      u = nu;
      v = nv;
    }
  }

  // METHODS: this method grows a branch, and it calls itself to grow smaller branches off it, which makes the bramble look (level 1 branch, 2 and 3 twigs).
  void addBranch(float u, float v, int level, float edgeLength)
  {
    float dir = 1;
    if (random(1) < 0.5)
    {
      dir = -1;
    }
    int steps = int(random(3, 9 - level * 2));
    float stepSize = 14.0 / level;
    for (int i = 0; i < steps; i = i + 1)
    {
      float nu = constrain(u + dir * random(stepSize * 0.6, stepSize * 1.2), 0, edgeLength);
      float nv = constrain(v + random(-3, 12), 4, 70);
      segments.add(new float[] {u, v, nu, nv, level});
      if (level < 3 && random(1) < 0.3)
      {
        addBranch(nu, nv, level + 1, edgeLength);
      }
      u = nu;
      v = nv;
    }
  }

  // METHODS: these two methods turn a point on the edge (u, v) into a real x and y on the screen.
  float screenX(float pu, float pv)
  {
    if (edge == 1)
    {
      return width - pv;
    }
    if (edge == 3)
    {
      return pv;
    }
    return pu;
  }

  float screenY(float pu, float pv)
  {
    if (edge == 0)
    {
      return pv;
    }
    if (edge == 2)
    {
      return height - pv;
    }
    return pu;
  }

  // ART AND CREATIVITY: noise() makes the glow go bright then dim then bright again at random, but it never drops below 60 percent so the bolt never disappears.
  void update()
  {
    float n = noise(seed + frameCount * 0.03);
    brightness = 0.6 + 0.4 * n;
    brightness = max(brightness, flash);
    flash = flash * 0.92;
  }

  // ART AND CREATIVITY: a very wide soft bloom goes round the main bolt first, then every piece is drawn three times: a blue-violet glow, a violet middle and a white core.
  void display()
  {
    blendMode(ADD);
    stroke(70, 40, 230, 20 * brightness);
    strokeWeight(40);
    for (int i = 0; i < segments.size(); i = i + 1)
    {
      float[] s = segments.get(i);
      if (s[4] == 0)
      {
        line(screenX(s[0], s[1]), screenY(s[0], s[1]), screenX(s[2], s[3]), screenY(s[2], s[3]));
      }
    }

    // LOOPS: branches get thinner and softer the further out they are (level 0 main bolt, 1 branch, 2 and 3 twigs).
    for (int pass = 0; pass < 3; pass = pass + 1)
    {
      for (int i = 0; i < segments.size(); i = i + 1)
      {
        float[] s = segments.get(i);
        float thin = 1.0 / (1 + s[4] * 1.2);
        if (pass == 0)
        {
          stroke(80, 50, 255, 45 * brightness * thin);
          strokeWeight(4 + 16 * thin);
        }
        if (pass == 1)
        {
          stroke(130, 100, 255, 150 * brightness * thin);
          strokeWeight(1 + 5 * thin);
        }
        if (pass == 2)
        {
          stroke(235, 228, 255, 255 * brightness);
          strokeWeight(0.6 + 2 * thin);
        }
        line(screenX(s[0], s[1]), screenY(s[0], s[1]), screenX(s[2], s[3]), screenY(s[2], s[3]));
      }
    }
    blendMode(BLEND);
  }
}